<div style="text-align: center; font-size: 13pt; font-weight: bold; color: #FF6600; margin-bottom: 6px;">Fiserv 2026</div>

# Graylog 7.1 on Ubuntu 24.04 — Install, Configure, and Cloud Foundry Log Drain

A reproducible single-VM install of Graylog 7.1 with MongoDB 8.0, plus a syslog
input configured to receive logs from Cloud Foundry's Loggregator.

## Architecture

Graylog 7.x is three cooperating services. They must share `password_secret`
and (typically) `root_password_sha2`.

```
                                +------------+    9000/tcp UI / API
                                | graylog-   |<-----+
                  certs (mTLS)  | server     |      |  http://<vm>:9000
       +----------------------> |            |      |
       |                        +------------+      |
       |                              | TLS         |
       v                              v             |
+----------------+              +------------+      |
| graylog-       |  9200 (TLS)  | OpenSearch | <----+
| datanode       |<------------ | (managed by data node)
| (manages OS)   |              +------------+
+----------------+
       ^
       |  27017 (replica set rs0)
       v
+----------------+
| MongoDB 8.0    |
+----------------+

CF Loggregator -> 514/tcp (or 6514/tcp TLS) -> Syslog TCP input on graylog-server
```

## Prerequisites

| Resource | Minimum | Notes |
|---|---|---|
| OS | Ubuntu 24.04 LTS | tested on `noble` |
| RAM | 16 GB | this guide sets `opensearch_heap=31g`; tune to ≤50 % of RAM and ≤31 g |
| Disk | 50 GB | journal + indices grow with traffic |
| Network in | 9000, 514 (or 1514/6514) | from operators / CF cells |
| Network out | none required | |
| Privileges | `sudo` | |

Substitute `192.168.1.125` below with your VM's address.

---

## 1. Add APT repositories

### MongoDB 8.0

```bash
sudo apt install -y gnupg curl ca-certificates
curl -fsSL https://www.mongodb.org/static/pgp/server-8.0.asc | \
  sudo gpg -o /usr/share/keyrings/mongodb-server-8.0.gpg --dearmor
echo "deb [signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" \
  | sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list
```

### Graylog 7.1

```bash
wget https://packages.graylog2.org/repo/packages/graylog-7.1-repository_latest.deb
sudo dpkg -i graylog-7.1-repository_latest.deb
```

```bash
sudo apt update
```

---

## 2. MongoDB — install and initiate as a single-member replica set

Graylog will work with a standalone MongoDB, but configuring even a one-member
replica set now saves a reconfigure later if you ever scale out. The data node
also expects the `replicaSet=rs0` URI parameter once enabled.

```bash
sudo apt install -y mongodb-org
```

Edit `/etc/mongod.conf` and add (or uncomment) the `replication` block:

```yaml
net:
  port: 27017
  bindIpAll: true        # bind to all interfaces; firewall is what restricts access

replication:
  replSetName: rs0
```

```bash
sudo systemctl enable --now mongod

# Create the replica set with a single member
mongosh --quiet --eval \
  'rs.initiate({_id: "rs0", members: [{_id: 0, host: "localhost:27017"}]})'
# Expect: { ok: 1 }
```

If you skip this step, Graylog will start, repeatedly fail to connect with
`UnknownHostException` or `NotWritablePrimary`, and crash-loop. See
[Troubleshooting](#troubleshooting).

---

## 3. Graylog Data Node

The data node embeds and manages OpenSearch. It does **not** expose the UI.

```bash
sudo apt install -y graylog-datanode
```

### Generate the shared secrets

```bash
PASSWORD_SECRET=$(< /dev/urandom tr -dc A-Z-a-z-0-9 | head -c 96)
ROOT_PASSWORD_SHA2=$(echo -n 'changeme' | sha256sum | awk '{print $1}')
echo "PASSWORD_SECRET=$PASSWORD_SECRET"
echo "ROOT_PASSWORD_SHA2=$ROOT_PASSWORD_SHA2"
```

`changeme` is the plaintext admin password used both at the data-node REST API
and (when reused below) at the Graylog UI. Store both values somewhere safe —
they are needed in step 4.

### Configure `/etc/graylog/datanode/datanode.conf`

The default config has commented examples and empty values for the keys we
care about. Replace whatever exists with a single canonical line per key. To
avoid leaving stale duplicates, **delete any matching line first, then append**.

```bash
sudo bash -c "cat <<EOF >> /etc/graylog/datanode/datanode.conf

# ---- managed settings (added by INSTALL.md) ----
password_secret = $PASSWORD_SECRET
root_password_sha2 = $ROOT_PASSWORD_SHA2
mongodb_uri = mongodb://localhost:27017/graylog?replicaSet=rs0
bind_address = 0.0.0.0
opensearch_heap = 4g
# ----
EOF"
```

`opensearch_heap` should be ≤ 50 % of system RAM and ≤ 31 g (above 32 g the JVM
loses compressed-OOPs and gets slower despite more memory). 4 g is a safe small
default; adjust for your VM.

If you re-run this, comment out or delete the original empty `password_secret =`
/ `root_password_sha2 = ` lines higher in the file so the appended ones are
authoritative (Graylog's parser is "last value wins", but duplicates are messy).

### Start

```bash
sudo systemctl enable --now graylog-datanode
journalctl -u graylog-datanode -n 30 --no-pager
```

The data node will report **"a security configuration is missing"** and listen
only on `8999` until the preflight wizard (step 5) provisions its TLS certs.
That is expected.

---

## 4. Graylog Server

```bash
sudo apt install -y graylog-server
```

### Configure `/etc/graylog/server/server.conf`

The server.conf default has the four target keys present (some commented out
as examples). To set each exactly once, **delete all matching lines first**,
then append a single canonical entry:

```bash
sudo cp /etc/graylog/server/server.conf /etc/graylog/server/server.conf.orig

for K in password_secret root_password_sha2 mongodb_uri http_bind_address; do
  sudo sed -i -E "/^[[:space:]]*#*[[:space:]]*${K}[[:space:]]*=/d" \
    /etc/graylog/server/server.conf
done

sudo bash -c "cat <<EOF >> /etc/graylog/server/server.conf

# ---- managed settings (added by INSTALL.md) ----
password_secret = $PASSWORD_SECRET
root_password_sha2 = $ROOT_PASSWORD_SHA2
mongodb_uri = mongodb://localhost:27017/graylog?replicaSet=rs0
http_bind_address = 0.0.0.0:9000
# ----
EOF"
```

`http_bind_address = 0.0.0.0:9000` exposes the UI on all interfaces. For
production behind a reverse proxy use `127.0.0.1:9000` and let nginx/haproxy
terminate TLS.

### Start

```bash
sudo systemctl enable --now graylog-server
```

---

## 5. Complete preflight setup

On first start the server runs a temporary **preflight web UI** on port 9000
that issues TLS certs to the data node. It generates a one-time admin password
and prints it in the log:

```bash
sudo grep 'Initial configuration is accessible' /var/log/graylog-server/server.log | tail -1
# example output:
# ... Initial configuration is accessible at 0.0.0.0:9000, with username 'admin' and password 'dCborxosLT'.
```

1. Open `http://192.168.1.125:9000`
2. Log in with `admin` and the password from the log
3. Click through the wizard — it provisions certs to the data node, OpenSearch
   starts on `:9200`, and the server transitions to the main UI
4. Log out and back in with `admin` / `changeme` (the `root_password_sha2` you
   set above)

To verify everything moved past preflight:

```bash
ss -ltn | grep -E ':(9000|9200|8999)\b'
# expect: 9000 (server), 9200 (opensearch TLS), 8999 (data node)

curl -s http://192.168.1.125:9000/api/system/lbstatus
# expect: ALIVE
```

---

## 6. Tune kernel for syslog throughput

Graylog's syslog inputs request a 1 MiB receive buffer; Ubuntu's default
`net.core.rmem_max` (~416 KiB) is below that. Raise it:

```bash
echo 'net.core.rmem_max=4194304' | sudo tee /etc/sysctl.d/99-graylog.conf
sudo sysctl --system
```

Restart `graylog-server` after creating the input below for the change to
apply to the input's socket. Without this you'll see a non-fatal `WARN` line
in `server.log` but ingestion still works.

---

## 7. Create the Cloud Foundry syslog input

### Via the UI

`System → Inputs → Select input: Syslog TCP → Launch new input`

| Field | Value | Why |
|---|---|---|
| Title | `cf-syslog` | freeform |
| Global | ✓ | runs on every server node |
| Bind address | `0.0.0.0` | accept from CF |
| Port | `514` | the standard syslog port; the graylog-server systemd unit ships with `CAP_NET_BIND_SERVICE`, so binding < 1024 works without root |
| Expand structured data | **on** | Loggregator uses RFC 5424 structured data for app/instance/source-type metadata; this turns each into a queryable field |
| Store full message | on | useful while developing pipelines |
| Allow throttling | off | CF will not appreciate backpressure |

If port 514 is unavailable, use `1514` and update the CF drain URL accordingly.

### Via the API (alternative)

```bash
curl -u admin:changeme -H 'X-Requested-By: cli' -H 'Content-Type: application/json' \
  -X POST http://192.168.1.125:9000/api/system/inputs \
  -d '{
    "title": "cf-syslog",
    "type": "org.graylog2.inputs.syslog.tcp.SyslogTCPInput",
    "global": true,
    "configuration": {
      "bind_address": "0.0.0.0",
      "port": 514,
      "recv_buffer_size": 1048576,
      "expand_structured_data": true,
      "store_full_message": true,
      "use_null_delimiter": false,
      "allow_override_date": true
    }
  }'
```

### Open the firewall

```bash
sudo ufw status
# if active:
sudo ufw allow 514/tcp comment 'graylog cf syslog drain'
```

Anything else between the CF cells and the VM (router, security group) must
also allow inbound TCP on 514.

---

## 8. Validate the syslog input

### 8.1 Loopback test (proves input + parsing)

```bash
ssh ubuntu@192.168.1.125 'NONCE=probe-$(date +%s); \
  printf "<134>1 $(date -u +%FT%TZ) testhost demo-app web/0 - - hello-graylog $NONCE\n" \
    | nc -q1 localhost 514; \
  echo sent nonce=$NONCE'
```

Wait ~5 s and search in the UI for the nonce, or via REST:

```bash
curl -sS -u admin:changeme -H 'X-Requested-By: cli' --get \
  --data-urlencode 'query=*' \
  --data-urlencode 'range=300' \
  --data-urlencode 'fields=timestamp,source,application_name,message' \
  --data-urlencode 'limit=5' \
  http://192.168.1.125:9000/api/search/universal/relative
```

> **Note:** The legacy `/api/search/universal/relative` endpoint requires the
> `fields` parameter or it returns HTTP 400. This is a quirk of that endpoint
> only — it does not affect ingest, nor the UI search, nor the V2 search API
> at `/api/views/search`. Ingestion never touches the search API.

### 8.2 Network-path test (proves CF cells can reach the VM)

Run on a workstation or jumphost — anywhere outside the VM:

```bash
printf '<134>1 %s workstation netcheck - - - hello from outside\n' "$(date -u +%FT%TZ)" \
  | nc -q1 192.168.1.125 514
```

Search Graylog for `source:workstation`. If it appears, the network path is
clear and CF will be able to drain logs to it.

### 8.3 Cloud-Foundry-shaped test (proves structured-data expansion)

Mimics what Loggregator actually emits:

```bash
ssh ubuntu@192.168.1.125 'printf "<14>1 %s cf-cell-01 my-app web/0 - [tags@47450 source_type=\"APP\" instance_id=\"0\" app_name=\"my-app\"] hello from fake CF\n" "$(date -u +%FT%TZ)" \
  | nc -q1 localhost 514'
```

Then dump the document's full field set:

```bash
curl -sS -u admin:changeme -H 'X-Requested-By: cli' --get \
  --data-urlencode 'query=cf-cell-01' \
  --data-urlencode 'range=600' \
  --data-urlencode 'fields=*' \
  --data-urlencode 'limit=1' \
  http://192.168.1.125:9000/api/search/universal/relative \
  | python3 -m json.tool
```

You should see fields including:

| Field | Source |
|---|---|
| `source` = `cf-cell-01` | syslog `HOSTNAME` |
| `application_name` = `my-app` | syslog `APP-NAME` |
| `process_id` = `web/0` | syslog `PROCID` |
| `tags@47450_source_type` = `APP` | structured data (real CF will use a different SD-ID) |
| `tags@47450_app_name` = `my-app` | structured data |
| `tags@47450_instance_id` = `0` | structured data |

The `tags@47450_*` field naming is Graylog prefixing each SD param with the
SD-ID. When real CF Loggregator traffic arrives the SD-ID is typically
something like `instance@47450` or `tags@47450` depending on event type — the
expansion mechanism is the same.

### 8.4 Check input is RUNNING

```bash
curl -s -u admin:changeme -H 'X-Requested-By: cli' \
  http://192.168.1.125:9000/api/system/inputstates \
  | python3 -m json.tool
```

`state` should be `RUNNING`. Other states (`FAILED`, `STARTING`, `STOPPED`)
indicate a problem; check `/var/log/graylog-server/server.log`.

---

## 9. Bind Cloud Foundry apps to the syslog drain

Cloud Foundry models a syslog drain as a **user-provided service**. No app
code changes are required — Loggregator forwards every line the app writes
to stdout/stderr, plus router access logs and platform events.

### Plain TCP (LAN/test)

```bash
cf create-user-provided-service graylog-drain -l syslog://192.168.1.125:514
cf bind-service my-app graylog-drain
cf restage my-app   # required — drains take effect on restage
```

### TLS (recommended for anything across an untrusted network)

Configure a Syslog TLS input on Graylog (port 6514, upload cert/key), then:

```bash
cf create-user-provided-service graylog-drain \
  -l syslog-tls://graylog.example.com:6514
cf bind-service my-app graylog-drain
cf restage my-app
```

### Verify drain is attached

```bash
cf service graylog-drain     # shows bound apps
cf logs my-app --recent      # confirm app is logging
```

Then in Graylog, search for `application_name:my-app` (or whatever app name
Loggregator assigns).

### Org/space-wide drain (operator action)

To drain every app in a foundation without binding each one, the platform
operator configures a system-wide drain in the CF deployment manifest
(`cf-syslog-drain` BOSH release / `system_metrics_syslog_drain_url`). That is
not something the `cf` CLI does.

---

## 10. What you'll see in Graylog

Loggregator tags every line via `source_type`:

| `source_type` | Meaning |
|---|---|
| `APP/PROC/WEB`, `APP/PROC/WORKER` | your app's stdout/stderr |
| `RTR` | Gorouter access logs (one per HTTP request, structured) |
| `STG` | staging / buildpack output |
| `CELL`, `LGR`, `HEALTH`, `API` | platform events |

### Recommended next steps

1. **Route `RTR` to its own stream.** Access logs are one-per-HTTP-request and
   will dominate volume. `System → Streams → Create stream → rule:
   source_type == RTR`. Then app logs and access logs stay separate.
2. **Rename the SD fields.** `tags@47450_app_name` is awkward to type. Add a
   pipeline rule that copies them to clean names:
   ```
   rule "rename CF SD fields"
   when has_field("tags@47450_app_name")
   then
     set_field("cf_app",        to_string($message.`tags@47450_app_name`));
     set_field("cf_instance",   to_string($message.`tags@47450_instance_id`));
     set_field("cf_source_type",to_string($message.`tags@47450_source_type`));
   end
   ```
3. **Adjust index rotation.** Default is size-based (~30 GB / index). Tune in
   `System → Indices`.

---

## Troubleshooting

### Data node crash-loops with `UnknownHostException`

Symptom: `systemctl status graylog-datanode` shows a high `NRestarts`; the
log spams `MongoSocketException: graylogNN: Temporary failure in name resolution`.

Cause: `mongodb_uri` in `datanode.conf` references hostnames that don't
resolve (e.g. a stock `mongodb://graylog01,graylog02,graylog03/...` template
on a single-node install).

Fix: replace with the actual reachable URI:
```
mongodb_uri = mongodb://localhost:27017/graylog?replicaSet=rs0
```
and ensure `rs.initiate(...)` has been run on the local MongoDB.

### Lost `admin` password

`root_password_sha2` is a one-way hash. Generate a new one and replace it:

```bash
NEW=$(echo -n 'mynewpw' | sha256sum | awk '{print $1}')
sudo sed -i -E "s|^root_password_sha2 = .*|root_password_sha2 = $NEW|" \
  /etc/graylog/server/server.conf
sudo systemctl restart graylog-server
```

The `admin` user is virtual (defined entirely from the conf file, not stored
in MongoDB), so this takes effect immediately.

### Input fails to start on port 514

Modern `graylog-server` systemd units include `AmbientCapabilities=
CAP_NET_BIND_SERVICE`, so port 514 normally works. If it doesn't, either:

- **Use port 1514** (no privilege needed) and update the CF drain URL, or
- **Add iptables redirect:**
  ```bash
  sudo iptables -t nat -A PREROUTING -p tcp --dport 514 -j REDIRECT --to-port 1514
  sudo apt install -y iptables-persistent
  ```

### Cluster status is yellow on a single-node install

Default index templates request 1 replica. With one OpenSearch node those
replicas can never be assigned, so the cluster reports yellow even when fully
healthy. Either add a second data node, or set replicas to 0 on the relevant
index sets in `System → Indices`.

### Search returns HTTP 400 "must not be empty (path = ... arg7)"

The legacy `/api/search/universal/relative` endpoint requires a `fields`
parameter. Add e.g. `--data-urlencode 'fields=message,source,timestamp'`.
Does not affect ingest or UI search.

---

## Reference: file & port summary

| Path | Purpose |
|---|---|
| `/etc/mongod.conf` | MongoDB config (replSetName must be set) |
| `/etc/graylog/datanode/datanode.conf` | Data node config |
| `/etc/graylog/server/server.conf` | Server config |
| `/var/log/graylog-server/server.log` | Server log (preflight password printed here) |
| `/var/log/graylog-datanode/datanode.log` | Data node + embedded OpenSearch log |
| `/var/lib/graylog-server/journal/` | Disk-backed input buffer |
| `/var/lib/graylog-datanode/opensearch/data/` | OpenSearch index data |

| Port | Service | Exposure |
|---|---|---|
| 9000 | graylog-server UI / REST API | external |
| 514 | Syslog TCP input (CF drain) | external |
| 8999 | Data node REST API | localhost |
| 9200 | OpenSearch (TLS) | localhost |
| 9300 | OpenSearch transport | localhost |
| 27017 | MongoDB | localhost |
