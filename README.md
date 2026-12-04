# Zabbix template for Proxmox Mail Gateway (REST API only)

A complete Zabbix **7.4** template for monitoring **Proxmox Mail Gateway** (tested against **PMG 9.1.6**) **via the REST API only**.

- **No agent, no SSH, no external scripts, no changes on the PMG host itself** — only read-only HTTPS calls to the PMG REST API.
- **Queue monitoring first-class**: per-queue message counts, recipients, volume and the age of the oldest deferred message, with adjustable alarm thresholds.
- Plus everything else that matters: node health, systemd services, cluster nodes, mail statistics, spam/virus counters, package updates, subscription status and certificate expiry.

## Features

| Area | What you get |
|---|---|
| **Mail queue** | Messages/recipients/bytes per Postfix queue (`deferred`, `active`, `incoming`, `hold`), total queue size, age of the oldest deferred and held message. Triggers on deferred growth, backed-up active queue, held mail, oversized queue and stale messages. |
| **Node health** | CPU utilization & iowait, load average (1/5/15 min relative to CPU count), memory & swap utilization, root filesystem usage (quarantine DB lives here), uptime, config-DB sync state (`insync`), estimated clock drift. |
| **Services** | LLD discovery of all PMG systemd services (`postfix`, `pmg-smtp-filter`, `pmgpolicy`, `pmgproxy`, `pmgdaemon`, `clamav-daemon`, ...) with normalized state and a *not running* trigger per service (one-shot jobs excluded via macro). |
| **Cluster** | LLD discovery of cluster nodes with per-node uptime, CPU, memory, load, `insync` and PMG version; *node unreachable* trigger when a node disappears from `/cluster/status`. Works for single-node installations too. |
| **Mail statistics** | Received/sent mail counts, spam rejected, junk ratio, virus detections (+ malware names), greylist/SPF/RBL/pregreet rejects, bounces, in/out traffic in bytes and average filter processing time — for the last hour and the last 5 minutes. |
| **Platform** | PMG version (`pmgversion`, `/version`), available package updates, subscription status/level, days until the next node certificate expires. |
| **Visualization** | 6 built-in graphs (queue size, mail flow per hour & 5 minutes, traffic bytes, system utilization, deferred queue age). |

---

## Architecture

The template uses **five master items of type `Script`** (Zabbix 7.4 script items). Each one:

1. authenticates against `POST /api2/json/access/ticket` using the macros `{$PMG.USER}` / `{$PMG.PASSWORD}`,
2. carries the returned ticket as `Cookie: PMGAuthCookie=...` (via the JS `HttpRequest` object),
3. auto-detects the node name from `GET /api2/json/nodes` (the local node is always the first entry) — no node-name macro needed,
4. performs one or more **read-only GET** calls,
5. returns a single JSON document.

All metrics are **dependent items** that extract values from these JSON documents with **JSONPath** preprocessing — one HTTP conversation feeds many metrics.

Two **dependent low-level discovery rules** build LLD data with JavaScript preprocessing:

- `pmg.services.discovery` — one item/trigger per systemd service,
- `pmg.cluster.nodes.discovery` — one set of items/triggers per cluster node.

```mermaid
flowchart LR
    subgraph Z["Zabbix server / proxy"]
        M["Script items\n(HttpRequest)"]
        D["Dependent items\nJSONPath"]
        L["Dependent LLD rules\nJS preprocessing"]
        T["Triggers"]
        G["Graphs"]
    end
    subgraph P["Proxmox Mail Gateway 9.x (unmodified)"]
        A["POST /api2/json/access/ticket"]
        N["GET /api2/json/nodes"]
        S["GET /nodes/{node}/status"]
        SV["GET /nodes/{node}/services"]
        Q["GET /nodes/{node}/postfix/queue/{deferred,active,incoming,hold}"]
        ST["GET /statistics/mail  /statistics/virus"]
        C["GET /cluster/status"]
        V["GET /version  /nodes/{node}/subscription\n/nodes/{node}/apt/updates\n/nodes/{node}/certificates/info"]
    end
    M -- "1m/2m/5m/1h schedules" --> A
    A -- ticket cookie --> M
    M --> N --> S & SV & Q & ST & C & V
    M -- "raw JSON" --> D
    M -- "raw JSON" --> L
    D --> T
    D --> G
    L --> T
```

### Collection schedule and API load

| Master item | Interval | API calls per collection |
|---|---|---|
| `pmg.queue.raw` | **1 min** | login + 4 queue endpoints |
| `pmg.node.raw` | 2 min | login + nodes + status + services |
| `pmg.cluster.raw` | 2 min | login + cluster/status |
| `pmg.stats.raw` | 5 min | login + 2x statistics/mail + statistics/virus |
| `pmg.version.raw` | 1 h | login + version + subscription + apt/updates + certificates/info |

Roughly **110 requests/hour**, all read-only. Script items are stateless, so the login ticket is re-acquired each cycle (valid for 2 hours on the PMG side; caching between items is not possible without shared state, and the load is negligible for PMG).

---

## Requirements

| Component | Requirement |
|---|---|
| Zabbix | **7.4** or newer (script items with `HttpRequest`; tested export version `7.4`). Zabbix 7.0/7.2 may import with minor adjustments. |
| PMG | 8.x / 9.x (tested: **9.1.6**). Everything is read-only; the `audit` role is sufficient. |
| Network | Zabbix server (or proxy) must reach `https://<pmg>:8006`. Self-signed certificates are accepted (script items do not verify TLS by default). |
| PMG user | A local user in realm `@pam` with role **`audit`** (read-only). |

---

## Setup

### 1. Create a monitoring user on PMG

In the PMG web UI: **Configuration → Access Control → Users → Add**

- User name: `monitoring`, Realm: `pam`
- Role: **`audit`** (read-only — can call every endpoint this template uses)
- Set a password.

Verify from the Zabbix server:

```bash
curl -sk https://<pmg-host>:8006/api2/json/access/ticket \
     -d 'username=monitoring@pam&password=<secret>'
```

The response must contain `"data":{"ticket":"PMG:...` .

### 2. Import the template

Zabbix UI: **Data collection → Templates → Import** and select
[`template_proxmox_mail_gateway_by_http_7.4.yaml`](template_proxmox_mail_gateway_by_http_7.4.yaml).

### 3. Create a host

**Data collection → Hosts → Create host**

- Host name: e.g. `pmg.example.com`
- Groups: anything (e.g. `Mail`)
- **No agent interface needed** — the template uses script items only.
- Link the template **Proxmox Mail Gateway by HTTP**.

### 4. Set macros (host level)

| Macro | Value |
|---|---|
| `{$PMG.URL}` | `https://<pmg-host-or-vip>:8006` |
| `{$PMG.USER}` | `monitoring@pam` |
| `{$PMG.PASSWORD}` | the password (mark the macro value as **Secret text**) |

`{$PMG.NODE}` stays empty — the node name is auto-detected. Set it only if PMG runs behind a front-end that changes the `/nodes` ordering (rare).

Within a minute the first values appear under **Latest data**. If `pmg.node.name` shows the expected node name, everything is wired correctly.

### 5. Cluster setups

Point the host at any node (or the VIP); the cluster discovery picks up **all** nodes from `/cluster/status` automatically. For a standalone PMG the discovery simply finds the local node.

---

## Macros reference

| Macro | Default | Description |
|---|---|---|
| `{$PMG.URL}` | `https://pmg.example.com:8006` | Base URL of the PMG REST API. |
| `{$PMG.USER}` | `monitoring@pam` | API user (realm `@pam`, role `audit`). |
| `{$PMG.PASSWORD}` | *(secret)* | Password of the API user. |
| `{$PMG.NODE}` | *(empty)* | Optional override for the node name. |
| `{$PMG.SERVICE.IGNORE}` | `^(pmg-hourly\|pmg-daily\|pmgreport\|pmgspamreport)$` | Regex of services without *not running* triggers (one-shot jobs). |
| `{$PMG.QUEUE.DEFERRED.WARN}` | `100` | Deferred queue messages → WARNING. |
| `{$PMG.QUEUE.DEFERRED.HIGH}` | `500` | Deferred queue messages → AVERAGE. |
| `{$PMG.QUEUE.TOTAL.WARN}` | `500` | Total queued messages → WARNING. |
| `{$PMG.QUEUE.ACTIVE.WARN}` | `200` | Active queue messages → WARNING. |
| `{$PMG.QUEUE.HOLD.WARN}` | `0` | Hold queue messages → WARNING (0 = any held mail). |
| `{$PMG.QUEUE.OLDEST.WARN}` | `86400` | Age of oldest deferred message (seconds) → WARNING. |
| `{$PMG.CPU.PUSED.MAX.WARN}` / `.HIGH` | `90` / `95` | CPU utilization % thresholds. |
| `{$PMG.LOAD.RATIO.WARN}` | `2` | Load average limit × CPU cores. |
| `{$PMG.MEM.PUSED.MAX.WARN}` / `.HIGH` | `90` / `95` | Memory utilization % thresholds. |
| `{$PMG.SWAP.PUSED.MAX.WARN}` | `50` | Swap utilization % threshold. |
| `{$PMG.ROOTFS.PUSED.MAX.WARN}` / `.HIGH` | `85` / `95` | Root filesystem usage % thresholds. |
| `{$PMG.IOWAIT.MAX.WARN}` | `30` | CPU iowait % threshold. |
| `{$PMG.TIMESKEW.MAX.WARN}` | `300` | Max clock drift between Zabbix and PMG (seconds). |
| `{$PMG.CERT.EXPIRY.WARN}` / `.HIGH` | `21` / `7` | Certificate expiry warning thresholds (days). |

---

## Metrics reference

### Mail queue — master item `pmg.queue.raw` (every 1 min)

Source: `GET /nodes/{node}/postfix/queue/{queue}?limit=100000` (`queue` ∈ `deferred`, `active`, `incoming`, `hold`). Each response carries a `total` field (complete count of queued recipients). Messages are counted per distinct `queue_id`, bytes are summed per message; `arrival_time` values give the age of the oldest message.

| Item | Type | Description |
|---|---|---|
| `pmg.queue.total` | unsigned | Distinct messages queued in all four queues. |
| `pmg.queue.recipients` | unsigned | Total (message, recipient) pairs — API `total` summed. |
| `pmg.queue.bytes` | bytes | Total volume of all queued messages. |
| `pmg.queue.deferred.messages` | unsigned | Messages whose delivery temporarily failed. **The key mail-flow health metric**: remote MTA down, DNS problems, rate limiting. |
| `pmg.queue.deferred.recipients` | unsigned | Recipient entries in the deferred queue. |
| `pmg.queue.deferred.bytes` | bytes | Volume of the deferred queue. |
| `pmg.queue.deferred.oldest` | seconds | Age of the oldest deferred message. Catches queues that drain too slowly even when the count stays low. |
| `pmg.queue.active.messages` | unsigned | Messages currently being delivered. Normally small; large + not draining = stalled transport. |
| `pmg.queue.incoming.messages` | unsigned | Accepted but not yet filtered — growth means `pmg-smtp-filter` cannot keep up. |
| `pmg.queue.hold.messages` | unsigned | Parked messages; they never leave on their own. |
| `pmg.queue.hold.oldest` | seconds | Age of the oldest held message. |

Triggers: deferred ≥ `{$PMG.QUEUE.DEFERRED.WARN}` (WARNING) / ≥ `{$PMG.QUEUE.DEFERRED.HIGH}` (AVERAGE), oldest deferred > 24 h, active queue backing up, hold queue not empty, total queue too large, plus *queue data missing* (AVERAGE).

### Node health — master item `pmg.node.raw` (every 2 min)

Source: `GET /nodes/{node}/status` and `GET /nodes/{node}/services`.

| Item | Type | Description |
|---|---|---|
| `pmg.node.name` | char | Auto-detected node name used for all node-scoped calls. |
| `pmg.node.cpu` | % | Overall CPU utilization (`status.cpu` × 100). |
| `pmg.node.iowait` | % | CPU wait-for-I/O time (`status.wait`) — disk pressure indicator. |
| `pmg.node.loadavg1` / `5` / `15` | — | Load averages (`status.loadavg`). |
| `pmg.node.cpu.cores` | — | Logical cores (`status.cpuinfo.cpus`), used by the load trigger. |
| `pmg.node.mem.used` / `.total` / `.pused` | bytes/% | Memory (`status.memory`). |
| `pmg.node.swap.used` / `.total` / `.pused` | bytes/% | Swap (`status.swap`). |
| `pmg.node.rootfs.used` / `.total` / `.avail` / `.pused` | bytes/% | Root filesystem — quarantine DB, queue and logs live here. |
| `pmg.node.uptime` | uptime | Host uptime (`status.uptime`). |
| `pmg.node.insync` | mapped | `1` = config DB in sync, `0` = out of sync > 3 min (`status.insync`). |
| `pmg.node.timedrift` | seconds | Estimated drift between Zabbix and PMG clocks. |
| `pmg.node.pmgversion` | char | e.g. `9.1.6-1/abcdef12` (`status.pmgversion`); *version changed* trigger. |
| `pmg.node.kversion` | char | Running kernel string. |

Triggers: API unreachable (HIGH, `nodata` 15 min), restart (uptime < 10 min), CPU/memory WARNING + AVERAGE, load × cores, swap, rootfs WARNING + AVERAGE, iowait, out-of-sync config DB, clock drift, version changed.

### Services — LLD `pmg.services.discovery` (from `pmg.node.raw`)

`GET /nodes/{node}/services` returns all known PMG systemd services with their raw `ActiveState`. The LLD rule exposes `{#SERVICE}`, `{#SERVICE.NAME}`, `{#SERVICE.DESC}` and `{#SERVICE.ONESHOOT}` (matched against `{$PMG.SERVICE.IGNORE}`).

| Item prototype | Description |
|---|---|
| `pmg.service.state[{#SERVICE}]` | Normalized state: `running` / `stopped` / `failed`. |

| Trigger prototype | Severity |
|---|---|
| `Service {#SERVICE.NAME} ({#SERVICE}) is not running` — fires for anything except `running`, unless `{#SERVICE.ONESHOOT}` = `1` | HIGH |

Discovered services typically include: `pmgproxy`, `pmgdaemon`, `pmgpolicy`, `pmg-smtp-filter`, `postfix`, `clamav-daemon`, `clamav-freshclam`, `postgres`, `pmgtunnel`, `pmgmirror`, `cron`, `rsyslog`, `ssh`, `systemd-timesyncd`/`chrony`, plus the one-shot jobs `pmg-hourly`, `pmg-daily`, `pmgreport`, `pmgspamreport` (excluded from triggering by default).

### Cluster nodes — LLD `pmg.cluster.nodes.discovery` (every 2 min)

Source: `GET /cluster/status?list_single_node=true`. Each entry carries the merged `/status` data of that node (for remote nodes PMG fetches it internally), so per-node metrics come free.

| Item prototype | Description |
|---|---|
| `pmg.cluster.node.uptime[{#NODE}]` | Node uptime — feeds the reachability trigger. |
| `pmg.cluster.node.cpu[{#NODE}]` | Node CPU utilization %. |
| `pmg.cluster.node.mem.pused[{#NODE}]` | Node memory utilization %. |
| `pmg.cluster.node.loadavg1[{#NODE}]` | Node 1-minute load. |
| `pmg.cluster.node.insync[{#NODE}]` | Config DB sync state (mapped). |
| `pmg.cluster.node.version[{#NODE}]` | PMG version per node. |

| Trigger prototype | Severity |
|---|---|
| `Cluster node {#NODE} is unreachable via API` (`nodata` 15 min) | HIGH |
| `Cluster node {#NODE}: config DB out of sync` | WARNING |
| `{#NODE}: high CPU / memory utilization` | INFO |

On single-node installations the last two duplicate the node-level triggers at INFO severity — harmless, documented here for completeness.

### Mail statistics — master item `pmg.stats.raw` (every 5 min)

Source: `GET /statistics/mail?starttime=<now-1h>&endtime=<now>`, `...?starttime=<now-5m>&endtime=<now>` and `GET /statistics/virus?...`.

| Item (1h window unless noted) | Type | Description |
|---|---|---|
| `pmg.mail.count` / `.count.in` / `.count.out` | unsigned | Mails processed / received / sent. |
| `pmg.mail.spam.in` | unsigned | Spam rejected on inbound. |
| `pmg.mail.spam.pct` | % | Junk ratio of all inbound mail. |
| `pmg.mail.virus.in` / `pmg.mail.virus.count` | unsigned | Virus mails (`statistics/mail` / total from `statistics/virus`). |
| `pmg.mail.virus.names` | char | Detected malware names with counts. |
| `pmg.mail.junk.in` | unsigned | All inbound junk (virus + spam + greylist + SPF + RBL + pregreet). |
| `pmg.mail.gl` / `.spf` / `.rbl` / `.pregreet` | unsigned | Greylisted / SPF-rejected / RBL-rejected / pregreet-rejected. |
| `pmg.mail.bounces.in` / `.out` | unsigned | Bounce mails (sender `<>`). |
| `pmg.mail.bytes.in` / `.out` | bytes | Traffic volume. |
| `pmg.mail.avptime` | seconds | Average filter processing time — rising = overloaded filter. |
| `pmg.mail.count.in.5m` / `.count.out.5m` / `.spam.in.5m` / `.bytes.in.5m` | unsigned | Same counters for the last 5 minutes (near-real-time). |

Trigger: virus detected in the last hour (WARNING, manual close).

### Version, subscription, certificates — master item `pmg.version.raw` (hourly)

Source: `GET /version`, `GET /nodes/{node}/subscription`, `GET /nodes/{node}/apt/updates`, `GET /nodes/{node}/certificates/info`.

| Item | Type | Description |
|---|---|---|
| `pmg.version` / `pmg.release` / `pmg.repoid` | char | Package version (`9.1.6-1`), release series (`9.1`), build repo id. |
| `pmg.subscription.status` | char | `active` / `notfound` / `new` / `invalid`. |
| `pmg.subscription.level` | char | Subscription level, if active. |
| `pmg.pkg.updates` | unsigned | Packages with pending upgrades from the cached apt list. |
| `pmg.cert.days` | days | Days until the certificate that expires next becomes invalid (negative = expired). |
| `pmg.cert.subject` | char | Subject of that certificate. |

Triggers: updates available (INFO, manual close), certificate expires < `{$PMG.CERT.EXPIRY.WARN}` days (WARNING), < `{$PMG.CERT.EXPIRY.HIGH}` days or expired (AVERAGE), subscription `notfound` (INFO).

---

## Value types and preprocessing design

- Master items are `TEXT` (JSON, history 1 day only) — dependent items carry the typed metrics, so history/trends storage stays small.
- All JSONPath extractions use *custom on fail: discard value*, so optional fields (e.g. subscription level on an unlicensed node) never break collection.
- Numeric counters that the API omits when there is no traffic are normalized to `0` inside the scripts.
- Auth failures make the script throw → the master item turns *unsupported* → the `nodata` triggers fire; the error text is visible in **Latest data**.

## Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| Items unsupported with `PMG: login failed, HTTP status 401` | Wrong user/password macros, user not `@pam`, wrong realm, or the user is disabled. |
| `HTTP status 596` / connection refused | Wrong `{$PMG.URL}` (include `:8006`), firewall between Zabbix and PMG. |
| `PMG: could not determine local node name` | The host at `{$PMG.URL}` answered but `/nodes` was empty — set `{$PMG.NODE}` manually. |
| *Queue data is missing* while other metrics work | The `audit` user lacks rights for `postfix/queue` — check role assignment. |
| `pmg.pkg.updates` stays 0 although upgrades exist | The apt package cache on the PMG node is stale — run `apt update` on the PMG host once (this is a PMG-side limitation; the API only reports the cached list). |
| Time drift trigger flapping | Both Zabbix server and PMG should run NTP; the item includes network latency (~tens of ms normally). |
| Duplicate CPU/memory alarms on single-node installs | The cluster LLD covers the local node too; severities there are INFO. Disable the prototypes if unwanted. |

## FAQ

**Does this modify anything on the PMG host?** No. Only `POST /access/ticket` (creates a login ticket, no state change) and GET requests are used. No agent installation, no user parameters, no SSH.

**Why per-cycle logins?** Zabbix script items are stateless; PMG (unlike PVE) has no API tokens. The login is one extra lightweight request per master item and keeps the template fully self-contained.

**Why not HTTP agent items?** HTTP agent items cannot reference another item's value (e.g. the login ticket) in their headers, so ticket-based auth is impossible with pure HTTP agent items. Script items with `HttpRequest` solve this natively, still 100% server-side.

**Can I monitor several PMG instances?** Yes — create one host per instance (or per cluster) and set the three macros per host.

## Files

| File | Description |
|---|---|
| `template_proxmox_mail_gateway_by_http_7.4.yaml` | The Zabbix template (import-ready export format, version 7.4). |

## License

MIT — see [LICENSE](LICENSE).
