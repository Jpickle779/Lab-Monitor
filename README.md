# Lab Control (`lab.example.arpa`) — Complete Guide & Architecture Reference

> [!NOTE]
> **What is `lab.example.arpa`?**
> **Lab Control** (also titled **Lab Monitor** in the browser tab and backed by the `<ORG>/custom-lab-dashboard` repository) is a standalone **Flask 3.x + SQLite + Vanilla JavaScript** homelab control center. It aggregates telemetry, security signals, inventory, backups, and documentation into a single web app without requiring Home Assistant or Grafana.

---

## 1. At a Glance

![sec01-at-a-glance.jpg](./assets/sec01-at-a-glance.jpg)

| Property | Value |
| :--- | :--- |
| **Live URL** | `https://lab.example.arpa` (reverse-proxied via Caddy to `<DASHBOARD_HOST>:8080`) |
| **Git Repository** | `https://github.com/<ORG>/custom-lab-dashboard.git` (Gitea) |
| **Active Development Branch** | `feature/ui-consolidation` (plus live Zenarmor & Tickets additions) |
| **Backend Stack** | Python 3.12 · Flask 3.x · Gunicorn · `requests` / `urllib3` · SQLite (`sqlite3`) |
| **Frontend Stack** | Vanilla JS (`infra.js`, `soc.js`, `tpot.js`, `app.js`, `kb.js`, `charts.js`, `palette.js`, `sourcelinks.js`, `ui.js`) · Custom CSS (`tokens.css`, `style.css`) · Vendored Inter & JetBrains Mono · Lucide SVG sprite |
| **Compendium & Export Libs** | EasyMDE 2.x (CodeMirror) · `marked` 12 · `highlight.js` 11 · DOMPurify · `html2canvas` · `jsPDF` (all vendored locally; zero third-party CDNs) |
| **Database** | Single SQLite file at `/app/data/dashboard_history.sqlite` (override via `HISTORY_DB_PATH`) |
| **Attachment Storage** | `/app/data/kb_attachments/` (pasted images, SHA-256 named, up to 10 MB) |

---

## 2. Architecture & Data Flow


![sec02-architecture-data-flow.jpg](./assets/sec02-architecture-data-flow.jpg)



![Detailed Architecture & Data Flow](./assets/sec02-detailed-architecture-flow.png)

### Core Architectural Principles
1. **One Source of Truth:** The top-bar health score, critical count, page `<title>`, sidebar status dots, and Command tiles all read from `GET /api/infra/summary`.
2. **Missing ≠ Healthy:** Unknown or stale categories (no data younger than 3× poll interval) are **excluded** from the health score and shown as `unavailable` or `Not collected` — never as `0` or a placeholder.
3. **Read-Only by Default:** Connectors only read from infrastructure. Automation execution requires explicit operator request, admin approval (optionally two-person via `AUTOMATION_TWO_PERSON=true`), and typed confirmation (`EXECUTE <id>`).
4. **SSRF & Network Guard:** Outbound integration URLs are validated against `INTEGRATION_ALLOWED_CIDRS` (default RFC1918 + `100.64.0.0/10`).

---

## 3. Health Score Model


![sec03-health-score-model.jpg](./assets/sec03-health-score-model.jpg)


The overall health score is a weighted average across **7 categories** (environmental sensors like WeeWX and Home Assistant are **never** included):

| Category | Weight | What It Measures |
| :--- | :---: | :--- |
| **Network** | `25` | Mean of active WAN gateways (online & loss < 5% & delay < 150 ms = 100; degraded = 70; loss ≥ 20% = 30; down = 0), % DNS resolvers answering, Omada health |
| **Compute** | `20` | Mean of % Proxmox nodes online and cluster quorum (`100` / `0`) |
| **Services** | `15` | % of HTTP service checks, Plex, Nextcloud, Breeze, and custom services reachable (`HTTP < 500`; powered-down targets excluded) |
| **Storage** | `15` | Mean of Proxmox pools (`< 80%` = 100, `< 90%` = 70, `< 95%` = 40, else 0; failed SMART = 0) and each NAS (worst of volume fill, RAID health, failed disk, disk ≥ 55 °C = 70) |
| **Backup** | `10` | Mean of % eligible Proxmox guests within RPO target (`INFRA_BACKUP_RPO_HOURS=24`, per-VMID overrides/exemptions) and inferred backup NAS rsync freshness (`INFRA_RSYNC_FRESH_HOURS=26`) |
| **Security** | `10` | `100 − 30×critical − 15×high − 5×medium` open security findings (floor `0`) |
| **Containers** | `5` | % of running/crashed Docker containers that are running and not unhealthy (clean exits ignored) |

- **Coverage:** `coverage = Σ(known weights) / Σ(all weights)`. A "good" score is downgraded to warning when coverage drops below **60%**.
- Click the **Health %** pill in the top bar (`Why this score?`) to inspect live per-category inputs and deductions.

---

## 4. Complete Page & Route Directory


![sec04-page-route-directory.jpg](./assets/sec04-page-route-directory.jpg)


Every view is addressable by URL hash: `#/<page>[/<tab>[/<sub>]][?range=1h&f.<key>=...]`.

### Operate
| Page | Route | What It Does | Data Sources |
| :--- | :--- | :--- | :--- |
| **Command** | `#/command` | Customizable executive dashboard with Key Indicators (health, security posture, recovery readiness, coverage, criticals, services, nodes, WAN, DNS, storage, memory/CPU, new devices), Active Incidents, Recent Changes (25 newest cross-source changes), Capacity, WAN/DNS/Services, Data Sources, and New Devices. Supports drag-and-drop, S/M/L/XL sizing, profiles (`Standard`, `Executive`, `Infrastructure`, `Network`, `Security`, `NOC wallboard`), and `My layout`. | All adapters + `kpi.*` metrics |
| **NOC Wall View** | `#/noc/kiosk` | Full-screen, chromeless Command view for wallboards; auto-refreshes continuously (`Esc` or *Exit NOC display* to leave). | Same as Command |
| **Incidents** | `#/incidents` | Unified "what's wrong" console (`active`, `findings`, `acked`, `resolved` tabs). Combines rule findings, core connector alerts, Breeze RMM alerts (`breeze_alert_state`), and SOC incidents. Supports Acknowledge, Suppress (with expiry), Accept, Reopen, and Snooze (1/4/24 h) plus detail drawers with evidence, impact, remediation, and matched Compendium runbooks. | Intelligence rules, core connectors, Breeze, SOC |
| **Tickets** | `#/tickets` | Ticket tracking and operational issue workflow integrated with Lab Control. | Internal ticket store / integrations |
| **Timeline** | `#/timeline` · `#/history` | **Events** tab: all derived infrastructure events (outages, reboots, migrations, restarts, IDS alerts, backups, new devices, config drift, cert renewals, findings) + core monitor log, 30-day histogram, CSV/JSON export. **Trends** (`#/timeline/trends` / `#/history`): SQLite-backed long-range charts (raw up to 3d, 15m rollup up to 45d, 1h rollup beyond). | `infra_events`, `monitor_events`, `infra_metrics`, `infra_metrics_rollup` |



### Centers — NOC & Performance
| Page / Tab | Route | What It Does | Data Sources |
| :--- | :--- | :--- | :--- |
| **NOC — Network** | `#/noc` | Logical topology (`WAN → OPNsense → VLANs → devices`), WAN latency/loss/bandwidth/failover, VLAN IP utilization, Kea DHCP leases, merged device inventory (with first/last seen and *Mark known*), resolver latency, and Zeek sensor summary. | OPNsense, Omada, DNS probes, NetAlertX, Zeek |
| **NOC — Wireless** | `#/network` · `#/noc/wireless` | TP-Link Omada controller status, switches (ports/PoE/counters), APs, connected clients, and wireless health. | Omada Open API |
| **NOC — Firewall** | `#/firewall` · `#/noc/firewall` | OPNsense firmware/update status, system resources, interface stats, gateway status, services, Unbound, DHCPv4 leases, VPNs (WireGuard/OpenVPN/IPsec), CARP VIP, and `pf` state-table count. | OPNsense REST API |
| **Performance** | `#/perf` | 8-tab deep performance center (`wan`, `interfaces`, `dns`, `virtualization`, `storage`, `applications`, `wireless`, `power`) showing live values + 24h/7d P50/P95/P99 stats, inferred *latency under load* (bufferbloat), HTTP connection phase timing (DNS/TCP/TLS/TTFB), and explicit *Unavailable metrics* lists. | OPNsense, NAS SNMP, DNS probes, Proxmox, HTTP checks, Docker, Omada, NUT |



### Centers — SOC (14 Subpages)
Read-only security operations workspace; never blocks or quarantines automatically.

| Subpage | Route | What It Does | Data Sources |
| :--- | :--- | :--- | :--- |
| **Overview** | `#/socover` | SOC posture summary, active SOC incidents, MTTD/MTTR metrics, wallboard mode, and admin **SOC settings** (networks, feeds, WAN detections, Additional detections). | All SOC collectors |
| **Intruder Detection** | `#/socdevices` | Segment-by-segment topology (`OPNsense → VLANs`), flagged/unreviewed devices, new/retired/moved devices, MAC/IP/hostname anomalies. | OPNsense, Omada, NetAlertX, Wazuh |
| **Network Activity** | `#/socnet` | Tabs: *Detections* (WAN DDoS & degradation/failover), *Traffic (NetFlow)*, *Firewall blocks*, *IDS alerts* (Suricata), *Zeek sensor* (6 sub-tabs: Overview, Traffic, DNS, TLS & JA4, Hosts, Pipeline), and *Visibility*. | OPNsense, PRTG NetFlow, Suricata, Zeek (SSH) |
| **Threat Intel** | `#/socintel` | Threat-intel feed status and IOC matches (Spamhaus DROP, Feodo, CISA KEV, EPSS, URLhaus, ThreatFox, OTX, AbuseIPDB). | Configured TI feeds + `sec_events` |
| **Auth & Access** | `#/socauth` | Overview, auth events, remote sessions, accounts & privileges, 7-day auth baseline anomalies, failed SSH/admin logins. | OPNsense auth log, Proxmox log, Wazuh |
| **DNS** | `#/socdns` | DNS detections (NXDOMAIN spikes, tunneling, DGA, DoT port 853, beaconing), per-client counts, newly observed domains, resolvers & policy, visibility limits. | Pi-hole #1/#2, Unbound, DNS probes |
| **Endpoints** | `#/socendpoint` | Wazuh agents, host inventory, endpoint alerts, and unmonitored hosts. | Wazuh, Proxmox, Breeze |
| **Attack Surface** | `#/socsurface` | Internet exposure (inferred), listening services, TLS & protocols, permissions, and surface changes. | TLS targets, OPNsense, Docker, Wazuh |
| **Vulnerabilities** | `#/socvulns` | Priority CVEs, **Greenbone** findings (separating live-telemetry IPs from `/24` sweep artifacts with a toggle), asset mapping, updates & EOL, and trends. | Greenbone (via Wazuh `wazuh-alerts-*`), CISA KEV, EPSS |
| **Deception** | `#/socdeception` | Deception monitoring and canary/honeypot correlation. | OpenCanary / T-Pot correlation |
| **Hunting** | `#/sochunt` | Interactive event search and threat-hunting queries across `sec_events`. | `sec_events` SQLite store |
| **Audit** | `#/socaudit` | Controls, configuration drift, security findings, backup checks, and audit trail. | Config snapshots, `/api/auth/audit` |
| **Coverage** | `#/soccoverage` | Detection gaps, network visibility, detection rule status, device coverage, and collector health. | SOC pipeline & collector metadata |
| **Posture & Signals** | `#/soc` | Original unified SOC posture & signal summary view. | OPNsense, Wazuh, TLS |


### Centers — Honeypot (T-Pot, 7 Subpages)
Live, read-only Elasticsearch queries against the T-Pot host (`infra/tpot.py`), with **External (WAN)** vs **Internal (LAN)** scope toggle and range selector.

| Subpage | Route | What It Does |
| :--- | :--- | :--- |
| **Overview** | `#/tpotover` | Total events, unique attackers, login attempts (and accepted), shell commands & downloads, IDS alerts (excluding engine noise), Elasticsearch cluster health, and 5-minute trend charts. |
| **Attackers** | `#/tpotattackers` | Top attacking source IPs with drill-down drawer and cross-links to event search. |
| **Credentials** | `#/tpotcreds` | Captured usernames, passwords, and accepted honeypot logins. |
| **Commands & Payloads** | `#/tpotcmds` | Shell commands executed and file downloads observed in honeypot sessions. |
| **IDS Alerts** | `#/tpotalerts` | Suricata alerts on T-Pot with optional *Engine alerts* noise filter. |
| **Sensors** | `#/tpotsensors` | Honeypot sensor breakdown and Elasticsearch index/storage health. |
| **Event Search** | `#/tpotevents` | Searchable raw T-Pot event table with detail drawers. |


### Centers — Zenarmor (14 Subpages)
Deep L7 next-gen firewall, TLS, web, and policy visibility from OPNsense Zenarmor:

| Subpage | Route | Focus |
| :--- | :--- | :--- |
| **Overview** | `#/zenover` | Zenarmor executive summary & engine health |
| **Connections** | `#/zenconn` | Active and recent L7 network connections |
| **Threats** | `#/zenthreat` | Detected threats & malware/phishing signals |
| **Blocks** | `#/zenblock` | Blocked sessions and policy enforcement events |
| **Web** | `#/zenweb` | HTTP/web application traffic breakdown |
| **DNS** | `#/zendns` | Zenarmor-observed DNS queries & categories |
| **TLS** | `#/zentls` | TLS inspection, SNI, and certificate metadata |
| **Devices** | `#/zendev` | Device-level L7 activity |
| **Sessions** | `#/zensess` | Session inspection and top talkers |
| **Activity** | `#/zenact` | Application & user activity timeline |
| **Policies** | `#/zenpol` | Configured Zenarmor security & filtering policies |
| **Categories** | `#/zencat` | Web & application category controls |
| **Configuration** | `#/zenconf` | Zenarmor engine & interface configuration |
| **System** | `#/zensys` | Zenarmor packet engine & database system status |


### Infrastructure, Sources & Knowledge
| Page / Section | Route | What It Does | Data Sources |
| :--- | :--- | :--- | :--- |
| **Virtualization** | `#/virt` · `#/compute` | **Cluster & guests** (`#/virt`): Quorum, nodes, guests with allocation vs actual usage, filter/column chooser, backup age vs RPO, and non-destructive right-sizing hints. **Proxmox details** (`#/virt/proxmox` / `#/compute`): Raw cluster/node/storage/HA/task view. | Proxmox VE API |
| **Containers** | `#/containers` | Container inventory, health, restarts, uptime, CPU/mem, ports, networks, volumes, compose projects, privileged/socket/host-net flags, plus clickable **Address** links from `data/container-links.json`. | Docker Socket Proxy (read-only) |
| **Storage & DR** | `#/storagedr` | Proxmox pools + growth forecast, SMART/wearout, Main NAS & Backup NAS (CPU, memory, RAID, disks, NICs), inferred rsync freshness, weekly **Config backups** status (`config_backup_status.json`), and DR readiness. | Proxmox, PRTG, NAS/NAS2 SNMP, Config backup JSON |
| **Assets** | `#/inventory` · `#/endpoints` · `#/importedassets` | **All assets** (`#/inventory`): Cross-source asset table + CSV export. **Endpoints** (`#/endpoints`): Deduplicated hosts (MAC → hostname → IP) + Breeze source-active alert diagnostics. **Lansweeper** (`#/importedassets`): Full Lansweeper-style asset detail pages (`#/importedassets?f.lsasset=<key>`). | Proxmox, Omada, OPNsense, Wazuh, Breeze, NetAlertX, Lansweeper |
| **Services** | `#/dnsp` · `#/depmap` · `#/envmon` · `#/aiops` | **DNS** (`#/dnsp`): Resolver availability/latency/discrepancies, Pi-hole, Unbound, `home.arpa` inventory. **Dependencies** (`#/depmap`): Interactive service dependency & outage-impact graph. **Environment** (`#/envmon`): WeeWX weather & Home Assistant sensors. **AI infra** (`#/aiops`): llama.cpp, Open WebUI, GPU exporter (hidden from nav when unconfigured). | DNS probes, Pi-hole, OPNsense, Proxmox, Docker, HTTP checks, WeeWX, HA, llama.cpp |
| **PRTG** | `#/prtg` | Sensor operations, device table (with IP mismatch check), groups, issue summaries, and NetFlow sensor (`<NETFLOW_SENSOR_ID>`) analytics. | PRTG API (`table.json`, `historicdata.json`) |
| **Compendium** | `#/compendium` | 3-pane Markdown knowledge base (folder tree, reader/editor, details/outline/backlinks). Supports EasyMDE (`Edit`/`Split`/`Preview`), `/` block menu, auto-save (2s), revisions, soft-delete Trash, Review queue, `.md`/`.zip` import, YAML front matter, `[[wikilinks]]`, callouts, pasted images, and PDF/MD export. | SQLite (`kb_*` tables) + `data/kb_attachments/` |


### System (Collapsible Group)
| Page | Route | What It Does |
| :--- | :--- | :--- |
| **Automation** | `#/automation` | Approval-gated workflow center: operator requests → admin approval (two-person optional) → admin execution (`EXECUTE <id>`). Supports `integration_sync` and Ansible Semaphore (requires dry-run within 24h), plus maintenance windows. |
| **Integrations** | `#/integrations` | Manage all built-in adapters and custom HTTP/SNMP/TCP services (`custom_<slug>`): endpoint overrides, encrypted write-only secrets, TLS verification, poll intervals, *Test draft*, *Sync now*, error history, unavailable metrics, Proxmox history backfill, and **Users & roles** (`viewer`, `operator`, `admin`). |
| **Toolbox** | `#/tools` | Live network probes (`DNS`, `TCP`, `TLS`, `HTTP`), TLS certificate watch, IT calculators (CIDR, timestamp, hash, JSON, password, bytes, Base64, UUID, IP), dashboard diagnostics, and lab console bookmarks. |
| **Settings** | `#/settings` | Appearance (Dark/Light, text size, fonts, custom token color overrides), Behavior, Recent Changes mute list, Account profile/password, and optional **Two-step verification (TOTP)** with 8 backup codes. |

---

## 5. Keyboard Shortcuts & Command Palette


![sec05-keyboard-shortcuts.jpg](./assets/sec05-keyboard-shortcuts.jpg)


| Shortcut | Context | Action |
| :--- | :--- | :--- |
| **`Ctrl+K` / `Cmd+K`** or **`/`** | Global | Open Command Palette (searches pages, tabs, guests, nodes, devices, VLANs, containers, open findings, Compendium notes/runbooks, bookmarks, and quick actions) |
| **`1` – `9`** | Global | Jump to pages in sidebar order |
| **`Esc`** | Global | Close drawers, menus, dialogs, or exit Focus / NOC wall mode |
| **`f`** | Compendium | Filter the folder & note tree |
| **`j` / `k`**, **`Enter`** | Compendium | Navigate list items and open |
| **`Ctrl+E` / `Cmd+E`** | Compendium | Toggle between Reading and Editing |
| **`Ctrl+S` / `Cmd+S`** | Compendium | Save note & record a revision |
| **`?`** | Compendium | Show keyboard shortcuts help |

---

## 6. Deployment, Configuration & Operations


![sec06-deployment-operations.jpg](./assets/sec06-deployment-operations.jpg)


### Start / Rebuild on Docker Host (`<DASHBOARD_HOST_IP>`)
> [!WARNING]
> Always deploy with Docker Compose (`docker compose up -d --build custom-lab-dashboard`). **Do not use `rebuild.sh`** in production—it publishes port `8080` on all interfaces and skips Compose networks and volumes.

```bash
cd /opt/custom-lab-dashboard
docker compose up -d --build custom-lab-dashboard
docker compose logs -f
```

### Key Environment & Data Files
- **`.env`**: Holds defaults for `PRTG_*`, `PROXMOX_*`, `OMADA_*`, `OPNSENSE_*`, `BREEZE_*`, `WAZUH_*`, `PIHOLE*`, `ZEEK_*`, `TPOT_*`, `NAS_SNMP_*`, `NUT_*`, `INFRA_SERVICE_CHECKS`, `INFRA_TLS_TARGETS`, `INFRA_BACKUP_RPO_HOURS` (default `24`), `INFRA_BACKUP_RPO_OVERRIDES` (e.g. `<VMID>:<HOURS>`), `INFRA_BACKUP_EXCLUDED_VMIDS` (e.g. `<EXEMPT_VMID>`), and `INTEGRATION_ALLOWED_CIDRS`. UI-entered settings in **Integrations** override `.env` and store secrets Fernet-encrypted via `/app/data/.integration_key`.
- **`data/certs/requests-ca-bundle.pem`**: Combined certifi roots + `pihole1-ca.crt` + `pihole2-ca.crt`, bind-mounted over Python's `certifi/cacert.pem` so Pi-hole TLS verification works without breaking `verify=False` adapters.
- **`data/container-links.json`**: Hand-maintained map of `{ "container-name": ["https://name.home.arpa"] }` matching `/etc/caddy/Caddyfile`.
- **`data/config_backup_status.json`**: Weekly server config-archive status written by `<PVE_PRIMARY_NODE>` and read by **Storage & DR → Config backups**.

### Backups & Disaster Recovery
- **Nightly Cron (`03:45 UTC`)**: `scripts/backup-db.sh` performs an online SQLite backup, runs `PRAGMA quick_check`, compresses with `zstd` to `~/backups/custom-lab-dashboard/nightly/dashboard_history-<UTC>.sqlite.zst` (plus `keys-<UTC>.tar` containing secrets and `kb_attachments/`), and retains the newest 7 copies.
- **Restore**:
  ```bash
  cd /opt/custom-lab-dashboard
  docker compose stop custom-lab-dashboard
  zstd -d ~/backups/custom-lab-dashboard/nightly/<file>.sqlite.zst -o data/dashboard_history.sqlite
  rm -f data/dashboard_history.sqlite-wal data/dashboard_history.sqlite-shm
  docker compose start custom-lab-dashboard
  ```
- **Compendium Purge Recovery**: Notes erased via *Delete forever* or *Empty Trash* are first dumped to `data/kb_purged/purge-<UTC>.json` (`chmod 600`), and attachment files on disk are never deleted by a purge.

### Quick API Health Checks
```bash
curl -s http://localhost:8080/api/ping
curl -s http://localhost:8080/api/infra/summary | jq
curl -s http://localhost:8080/api/kb | jq '.articles | length'
```

---

## 7. Deep Dive: How Signals, Findings & SOC Events Feed One Timeline


![sec07-signal-to-timeline-pipeline.png](./assets/sec07-signal-to-timeline-pipeline.png)


Every background collection cycle in `app/infra/collector.py` (`tick()`) runs under an exclusive `flock` on `/app/data/.infra_collector.lock` and executes the pipeline in strict order:

```text
collector.tick() [leader worker only]
  ├─ 1. Poll due adapters (parallel ThreadPoolExecutor, timeout 90s)
  │     ├─ Save payload to infra_latest + status/errors to infra_integration_status
  │     ├─ Recovery/failure events (≥3 fails → warning, recovery after ≥2 → info)
  │     └─ If breeze succeeded → breeze_lifecycle.reconcile(payload)
  ├─ 2. Poll legacy core connectors (PRTG / Proxmox / Omada / OPNsense)
  ├─ 3. derive.process(collected, latest)
  │     └─ Diffs prev vs new snapshot → emits reboot/restart/migration/new_device/
  │        certificate/software_update/availability/ephemeral events → infra_events
  ├─ 4. intelligence.run(latest)
  │     ├─ Evaluates 68 @rule(...) functions against fresh_sources() only
  │     ├─ store.sync_findings(findings, ran_rules) [hysteresis + flapping logic]
  │     ├─ Emits 'finding' / 'finding_flap' events + post-resolve 'kb' runbook prompts
  │     └─ Records posture.score metric
  ├─ 5. soc_pipeline.process(collected, latest)
  │     ├─ Isolated _step() ingestion → sec_events (deduped by hash of source+event_id)
  │     ├─ auth_baseline() (7-day learning) + intel.match() (every 300s)
  │     ├─ correlate.run(settings) → sec_incidents + 'security'/'network' timeline events
  │     └─ notify() → 'security_alert' timeline event + optional ntfy push
  ├─ 6. kpi.record() → records kpi.* time-series metrics
  └─ 7. Every 600s: rollup_metrics() (15m/1h) · Every 3600s: prune_metrics()
```

### Event Routing Matrix: Timeline vs. Recent Changes vs. Bell
All normalized events are stored in `infra_events` with **UTC ISO-8601 timestamps** (`store.to_utc_iso()` converts offsets like `-0500` to `+00:00` so text sorting and range queries never misorder events). Legacy snapshot diffs remain in `monitor_events` and are merged at read time.

| Surface | Function / Query | Event Kinds Included | Intentionally Excluded (Noise Control) |
| :--- | :--- | :--- | :--- |
| **Timeline** (`#/timeline`) | `views.timeline()` | **All** `infra_events` kinds + legacy `monitor_events` (as `kind: 'monitor'`) | Nothing — full historical record |
| **Command → Recent Changes** | `views.recent_changes(25)` | `CHANGE_KINDS`: `change`, `software_update`, `migration`, `reboot`, `restart`, `config_drift`, `certificate`, `availability`, `backup`, `task_failure`, `power`, `new_device`, `storage`, `integration`, `finding`, `security_alert`, `network`, `weather_alert`, `health`, `breeze_alert` + `LEGACY_CHANGE_KINDS` (`prtg_down`, `prtg_recovery`, `prtg_warning`, `prtg_warning_clear`, `connector_error`, `connector_recovery`, `guest_offline`, `guest_online`, `opnsense_gateway`, `omada_health_drop`, `omada_health_recover`, `opnsense_health_drop`, `opnsense_health_recover`, `dashboard_gap`) | `security` (high-volume IDS/FIM), `kb` (runbook prompts), `internal`, `hardware` (raw sensor ticks), `ephemeral` (throwaway containers), `finding_flap` (quick reopens), `dashboard_start`, `opnsense_states` |
| **Notification Bell** (top bar) | `views.notifications(since)` | `NOTIFY_KINDS`: `security_alert`, `finding`, `availability`, `new_device`, `reboot`, `restart`, `software_update`, `certificate`, `monitor` *(non-info only)*, `kb` | IDS stream (`security`), bookkeeping, `ephemeral`, `finding_flap`, `info`-level legacy `monitor` rows |

- **2-minute deduplication:** In `recent_changes()`, identical consecutive rows (same `source` + `message` within `< 120s`, such as one boot event per Gunicorn worker) collapse into a single row with a `×N` repeat count.
- **Runbook verification prompts (`kind: 'kb'`):** When a finding resolves after being open for ≥ **1 hour** (`RUNBOOK_PROMPT_MIN_OPEN_S=3600`), `intelligence._runbook_verify_events()` matches up to **3** Compendium runbooks via `match_kb_by_systems()` and emits one prompt per runbook per **24 hours** (`RUNBOOK_PROMPT_REPEAT_S=86400`).

---

## 8. Finding Lifecycle, Hysteresis & Flapping (`infra_findings`)

![sec08-finding-lifecycle-hysteresis.png](./assets/sec08-finding-lifecycle-hysteresis.png)

Every rule returns findings identified by a deterministic **20-character SHA-1 fingerprint**: `sha1(f"{rule_name}|{key or title}")[:20]`.

1. **Missing Source Guard (`ran_rules`):** A rule only runs if every source in its `sources=[...]` list is fresh (age ≤ `max(poll × 3, 180s)`). If a rule is skipped or throws an exception, it is omitted from `ran_rules` so a missing/failing API **can never auto-resolve** an open finding.
2. **Proxmox Completeness Guard:** `backup_rpo` is additionally skipped if `guests_complete` or `backup_archives_complete` is `False`.
3. **Clear Hysteresis (`absent_since`):** When an open/acknowledged finding disappears from a cycle where its rule ran:
   - First missing cycle sets `absent_since = now` (finding stays open).
   - It resolves only once absent for **`INFRA_FINDING_CLEAR_SECONDS`** (default **900s / 15 min**).
4. **Flap Detection & Quiet Reopens:**
   - **Reopen:** A resolved finding that returns increments `reopen_count`, updates `last_opened = now`, and keeps `first_detected` permanently unchanged.
   - **Quiet reopen (`finding_flap`):** If it returns within **`INFRA_FINDING_REOPEN_QUIET_SECONDS`** (default **3600s / 1 h**) of resolving, it emits `kind: 'finding_flap'` instead of `'finding'` — recorded on Timeline, hidden from Recent Changes and Bell.
   - **Flapping hysteresis:** If `reopen_count ≥ 2` and `last_opened` is within the last **24 h**, `finding_is_flapping()` returns `True` and requires **`INFRA_FINDING_FLAP_CLEAR_SECONDS`** (default **7200s / 2 h**) of continuous absence before resolving.

---

## 9. Unified Incidents Merge (`views.incidents()`)

![sec09-unified-incidents-merge.png](./assets/sec09-unified-incidents-merge.png)

The **Incidents** page (`#/incidents`) merges **4 distinct data sources** into one normalized list (sorted by open-before-resolved, severity, and `first_seen`):

| ID Prefix | Origin | Source Table / Payload | Deduplication & Action Semantics |
| :--- | :--- | :--- | :--- |
| **`f:<fingerprint>`** | Infrastructure Intelligence Rules | `infra_findings` | Acknowledge / suppress with reason; reopen. Flapping badge comes from `finding_is_flapping()`. |
| **`a:<source>\|<title>`** | Core Connector Alerts | `legacy.alerts` | Critical alerts already covered by a fresh infra adapter (`_LEGACY_COVERED_BY`) are suppressed to avoid double-counting. Snoozes (1/4/24 h) live in `alert_acks`. |
| **`b:<alert_id>`** | Breeze RMM Alert Lifecycle | `breeze_alert_state` | Reconciled only on complete paginated polls (`ABSENT_POLLS = 2`). Retired devices are excluded (`device_retired`). Local actions (Ack / Suppress 1–720 h / Accept / Restore) **never** write back to Breeze. |
| **`s:<id>`** | SOC Correlated Incidents | `sec_incidents` | WAN connectivity incidents classify as `availability`; all others as `security`. Actions map to SOC incident status (`open`, `investigating`, `false_positive`, `accepted_risk`, `resolved`). |

---

## 10. Deep Dive: SOC Pipeline & Correlation Engine

![sec10-soc-correlation-engine.png](./assets/sec10-soc-correlation-engine.png)

### Isolated Ingestion Order (`app/infra/sec/pipeline.py`)
Every step runs inside `_step(name, fn)` so a single parser error is recorded in `pipeline_errors` (surfaced on **SOC → Coverage**) without stopping the pipeline:

1. **OPNsense:** Suricata IDS (`from_ids`), auth log (`from_opnsense_auth`), Tailscale diff (`from_tailscale`), firewall log sample (`network.ingest_firewall`), NetFlow (`network.ingest_flows`), network rules (`network.run`), WAN DDoS/failover (`wan.run`).
2. **Proxmox / Wazuh / Honeypots / CrowdSec:** Proxmox auth, Wazuh alerts + `wazuh_gap_check()` + daily SSH logins, OpenCanary, T-Pot, CrowdSec.
3. **DNS (`pihole1`, `pihole2`):** Bounded ingest (max `SOC_PIHOLE_MAX_ROWS=5000`/poll) + DNS rules (NXDOMAIN spikes, tunneling, DGA, DoT port 853, beaconing).
4. **Cross-cutting:** Device sightings/moves (`devices.run`), Lab Control `audit_log` tail (`labcontrol_audit_id`), config drift every **300s** (`audit.run`), additional SOC checks (`observations.process`).
5. **Freshness & Store:** `_fresh_enough()` drops replayed lines older than retention (`events_days`), then `store.upsert_events()` inserts new rows (deduped by deterministic hash ID of `source + source_event_id`).
6. **Second-pass Enrichment:** `auth_baseline()` (7-day learning period; flags public-IP logins as `high` and new private sources as `low`/`info`) and `intel.match(24)` every **300s**.
7. **Correlation:** Whenever `new_ids` is non-empty (or every **120s**), `correlate.run(settings)` executes.
8. **Background Thread (every 600s):** `vulns.refresh`, `intel.fetch_due`, `hostinv.refresh`, `digest.generate`.

### Entity Resolution (`correlate.entity_of()`)
Events are grouped around a single canonical entity before rules run (highest specificity wins):
1. `mac:<src_mac>` (if `src_mac` is present)
2. `mac:<mapped_mac>` (if `src_ip` is private and seen in `sec_device_sightings` within the last **2 days**)
3. `ip:<src_ip>` (public or unmapped IP)
4. `config:<hostname|'lab'>` (for `category == 'config'`)
5. `user:<username>` (if attributed to a user without IP/MAC)
6. `host:<hostname>` / `check:<target>` (for `soc_checks` or host-only events)
7. `source:<source>` (fallback — **never** correlated by `multi_source` so unrelated adapter buckets cannot merge)

### All 9 SOC Correlation Rules (`app/infra/sec/correlate.py`)
One open incident exists per `(rule, entity)` (`corr_key = "<rule>|<entity>"`). New matching events update the existing incident, link into `sec_events.incident_id`, and only append a note / re-notify if severity escalates.

| Rule | Trigger Condition (24 h Window) | Severity & Confidence | Notes |
| :--- | :--- | :--- | :--- |
| **`multi_source`** | ≥ **2** independent detection categories (`device`, `network`, `ids`, `deception`, `threat_intel`, `dns`, `endpoint`, `auth`) on one non-`source:` entity, with either ≥ 2 categories at `medium+` **or** any `high`/`critical` backed by a 2nd category | Max event severity (`+1` tier if ≥ 3 `medium+` categories) · `high` if ≥ 3 cats else `medium` | Core cross-source correlation; writes verbatim per-category breakdown into `explanation` |
| **`deception`** | Any non-`info` `deception` event (T-Pot external background noise stays `info` and is excluded) | `high` · `high` | Decoys have no legitimate users |
| **`brute_force`** | ≥ **10** `auth_failure` events from the same actor (or target if unattributed) inside a **1-hour sliding window** (`_max_window(fl, 3600)`) | `medium` (`high` if followed by `auth_success` within 1 h) · `high` | Tracks attempted usernames and target hosts |
| **`ti_communication`** | `threat_intel` event with `outcome == 'allowed'` and severity `high`/`critical` | `high` · `medium` | Explicitly notes communication was observed, not proven compromise |
| **`ids_allowed`** | `ids` (Suricata) event with `outcome == 'allowed'` and severity `high`/`critical` | `high` · `medium` | Signatures matched but were not blocked |
| **`flagged_device`** | Rule `device_flagged_present` or `device_retired_returned` | Max event severity · `high` | Human-classified unauthorized/suspicious/retired device reappeared |
| **`security_config`** | `category == 'config'` with severity `high`/`critical` | `medium` · `high` | Accounts, ACLs, port-forward changes |
| **`wan_ddos`** | Per-WAN (`wan:<slot>`) inbound peak exceeding baseline threshold with ≥ 1 corroborating signal (gateway loss/latency, same-WAN Suricata flood, or firewall block surge) | `medium` / `high` (from `wan.py`) | Bandwidth-only bursts stay `info` and do **not** open an incident |
| **`wan_connectivity`** | Per-WAN sustained gateway down, loss, or elevated latency (optionally enriched with observed traffic shift to the alternate WAN) | From `wan.py` | Routed to Timeline as `kind: 'network'` and Incidents as `category: 'availability'` |

### Suppressions, Cooldowns, Notifications & MTTx
- **30-Day Re-suppression:** Closing a SOC incident as `false_positive` or `accepted_risk` suppresses the exact `(rule, entity)` pair for **30 days** (`SUPPRESS_DAYS = 30`) unless new evidence arrives at a **higher severity**.
- **Explicit Suppressions:** `sec_suppressions` supports rule-wide, entity-wide, or `(rule, entity)` rules.
- **Notifications (`correlate.notify()`):** Fires only when severity ≥ `notify.min_severity` (default `high`), outside `cooldown_minutes` (default **60 min**), and outside any active `maintenance_windows` matching the entity (or `*`/`all`/`security`). Writes a `security_alert` row to `infra_events` and optionally POSTs to `NTFY_URL` (minimal or full detail).
- **MTTD / MTTA / MTTR (`correlate.mttx(30)`):** Computed as **medians** over the past 30 days (`MTTD = created_at − first_ts`, `MTTA = acknowledged_at − created_at`, `MTTR = closed_at − created_at`).

---

## 11. Complete Intelligence Rule Catalog (68 Rules)

![sec11-intelligence-rule-catalog.png](./assets/sec11-intelligence-rule-catalog.png)

All rules live in `app/infra/intelligence.py` and run only when every listed source is fresh:

| Domain | Rule Names |
| :--- | :--- |
| **Proxmox & Compute** | `proxmox_token_privileges`, `vm_rightsizing`, `node_load`, `ha_spof`, `node_temperature` *(via `pve_sensors`)*, `inventory_drift`, `legacy_posture` |
| **Backups & DR** | `backup_rpo`, `backup_failures`, `backup_verification`, `backup_single_target`, `backup_restore_test`, `config_backup_stale`, `snapshot_age`, `rsync_replication_stale`, `rsync_job_failed`, `rsync_job_stale`, `rsync_no_schedule`, `rsync_mirror_deletes`, `rsync_unencrypted`, `rsync_coverage_low` |
| **Storage, NAS & UPS** | `storage_capacity`, `disk_health`, `nas_service_down`, `nas_raid_degraded`, `nas_disk_health`, `nas_disk_hot`, `nas_raid_none`, `nas_volume_full`, `nas_raid_label`, `nas_smart_attributes`, `nas_raid_health`, `backup_nas_unreachable`, `snmp_cleartext`, `ups_runtime`, `ups_load_high`, `ups_battery_age`, `ups_runtime_short`, `ups_selftest` |
| **Network, DNS & WAN** | `gateway_quality`, `dns_resolvers`, `dns_egress`, `pihole_spike_1`, `pihole_spike_2`, `unknown_devices`, `netalertx_devices`, `tailscale_health`, `zenarmor_health`, `sensitive_reachability`, `config_drift`, `performance_degradation` |
| **Security, IDS & Vulns** | `ids_alerts`, `security_services`, `cert_expiry`, `wazuh_agents`, `wazuh_manager`, `zeek_sensor`, `deception_touch`, `tpot_honeypot`, `crowdsec_local`, `greenbone_vulns`, `image_cves` |
| **Containers & Endpoints** | `container_security`, `image_updates`, `breeze_checkin` |
| **Platform & Environment** | `integration_gaps`, `repeated_failures`, `weather_alerts` *(WeeWX; excluded from health score)* |

---

## 12. SQLite Schema Reference (`dashboard_history.sqlite`)

![sec12-sqlite-schema-reference.png](./assets/sec12-sqlite-schema-reference.png)

| Group | Tables |
| :--- | :--- |
| **Core & Auth** | `users`, `audit_log`, `monitor_events`, `alert_acks`, `bookmarks`, `ops_note` |
| **Infra Platform (`infra/store.py`)** | `infra_integration_config`, `infra_secrets`, `infra_integration_status`, `infra_integration_errors`, `infra_score_exclusions`, `infra_latest`, `infra_metrics`, `infra_metrics_rollup`, `infra_devices`, `infra_events`, `infra_findings`, `automation_requests`, `maintenance_windows`, `infra_field_values`, `infra_custom_adapters`, `user_prefs`, `breeze_alert_state`, `breeze_lifecycle_meta` |
| **SOC Engine (`infra/sec/store.py`)** | `sec_events`, `sec_incidents`, `sec_incident_activity`, `sec_device_profile`, `sec_device_sightings`, `sec_device_presence`, `sec_device_history`, `sec_fw_agg`, `sec_flow_top`, `sec_dns_daily`, `sec_dns_domains`, `sec_ti_indicators`, `sec_ti_feeds`, `sec_ti_lookups`, `sec_vuln_state`, `sec_config_snapshots`, `sec_cursors`, `sec_saved_searches`, `sec_suppressions` |
| **Compendium** | `kb_folders`, `kb_articles`, `kb_revisions`, `kb_activity`, `kb_frontmatter_backup`, `kb_attachments`, `kb_import_reports` |

---

## 13. Complete REST API Reference

![sec13-rest-api-reference.jpg](./assets/sec13-rest-api-reference.jpg)

Authentication uses the signed Flask session cookie `labdash_session` (optional TOTP 2FA). Viewer accounts are read-only except for `VIEWER_ALLOWED_WRITES` (`/api/auth/logout`, `/api/auth/password`, `/api/auth/profile`, `/api/auth/login`, `/api/infra/prefs/*`).

### Core, Auth, Tools & Compendium (`app/app.py`)
| Prefix / Route | Methods | Purpose |
| :--- | :--- | :--- |
| `/` · `/login` | `GET` | SPA HTML shell & login page |
| `/api/ping` | `GET` | Liveness check |
| `/api/auth/login` · `/api/auth/logout` · `/api/auth/me` | `POST` / `GET` | Session login, logout, current user & role |
| `/api/auth/2fa` · `setup` · `enable` · `disable` · `verify` · `backup-codes` | `GET` / `POST` | Optional TOTP two-step verification & 8 single-use backup codes |
| `/api/auth/password` · `/api/auth/profile` · `/api/auth/audit` | `POST` / `GET` | Password/display-name updates & filterable audit log |
| `/api/health` · `/api/history` · `/api/logs` | `GET` | Core snapshot (overlaid by `views.align_legacy()`), SQLite snapshot history, `monitor_events` |
| `/api/prtg/netflow` | `GET` | PRTG NetFlow sensor (`<NETFLOW_SENSOR_ID>`), 120s cache |
| `/api/alerts/ack` · `/api/inventory.csv` | `POST` / `GET` | Snooze legacy connector alerts (`alert_acks`); export cross-source inventory CSV |
| `/api/bookmarks` · `/api/bookmarks/<id>` · `/api/ops-note` | `GET` / `POST` / `PUT` / `DELETE` | Lab console bookmarks & Command shift note |
| `/api/tools/dns` · `tcp` · `tls` · `http` · `certs` · `stats` | `POST` / `GET` | Live Toolbox network probes, TLS watch, dashboard stats |
| `/api/kb` · `/api/kb/search` · `/api/kb/related` · `/api/kb/activity` | `GET` | Load KB (ETag/304), full-text search, runbook token matching (≤ 5), activity feed |
| `/api/kb/articles` · `/api/kb/articles/<id>` · `review` · `merge` · `revisions` | `GET` / `POST` / `PUT` / `PATCH` / `DELETE` | Create, read, auto-save, publish, merge, review, restore revisions, soft-delete |
| `/api/kb/folders` · `/api/kb/folders/<id>` · `/api/kb/tags/rename` | `POST` / `PATCH` / `DELETE` | Folder CRUD & tag rename/merge |
| `/api/kb/capture` · `/api/kb/import` · `/api/kb/import-reports` | `POST` / `GET` | Quick capture into `Inbox`, `.md`/`.zip` import, import report history |
| `/api/kb/attachments` · `/api/kb/attachments/<id>[/<name>]` | `POST` / `GET` | Upload/serve pasted images (PNG/JPEG/GIF/WebP, ≤ 10 MB) |
| `/api/kb/trash` · `/api/kb/trash/purge` | `GET` / `POST` | List/restore soft-deleted items; purge (dumps JSON to `data/kb_purged/` first) |

### Infrastructure Platform (`/api/infra`, `app/infra/api.py`)
| Route | Methods | Purpose |
| :--- | :--- | :--- |
| `/summary` · `/me` · `/source-config` | `GET` | Single-source-of-truth health/critical/nav tones, user role, external "Open in source" URL config |
| `/section/<name>` · `/tpot/<view>` | `GET` | Section payloads (`overview`, `noc`, `soc`, `performance`, `virtualization`, `containers`, `storage_dr`, `dns`, `ai`, `environment`, `dependencies`, `automation`, etc.) & live T-Pot views |
| `/incidents` · `/findings` · `/findings/<fp>/status` | `GET` / `POST` | Unified Incidents feed, findings list, ack/suppress/reopen finding |
| `/breeze/lifecycle` · `/breeze-alerts/<alert_id>/status` | `GET` / `POST` | Breeze alert reconciliation diagnostics (`?preview=1` dry run) & local alert actions |
| `/timeline` · `/notifications` · `/search-index` | `GET` | Merged timeline + 30d daily counts, Notification Bell feed, Command Palette index |
| `/metrics` · `/annotations` · `/kpis` | `GET` | Raw/15m/1h metric series + `&stats=1`, chart event/maintenance overlays, Command KPIs + live breakdowns |
| `/devices` · `/devices/<mac>/known` | `GET` / `POST` | Merged device inventory & mark known/note |
| `/impact/<node_id>` · `/virt/guest` · `/backup-verify/<vmid>` | `GET` | Outage-impact traversal, Proxmox guest detail, backup restore-test detail |
| `/assets` · `/assets/detail` · `/assets/section` · `/assets/extra` | `GET` | Lansweeper / imported asset inventory & detail tabs |
| `/assets/import` · `/assets/ingest` · `ingest-extra` · `ingest-detail` | `POST` | CSV import & PowerShell agent detail ingest |
| `/integrations` · `/integrations/<name>` · `test` · `sync` | `GET` / `POST` | Adapter config, encrypted secrets, test draft, force sync |
| `/custom-adapters` · `/custom-adapters/<slug>` · `/score-exclusions` | `POST` / `DELETE` | Custom HTTP/SNMP/TCP services & powered-down score exclusions |
| `/rules/health` · `/prtg/history` · `/prtg/history/sync` · `/backfill/proxmox` | `GET` / `POST` | Rule exception status, PRTG sensor archive, Proxmox RRD backfill |
| `/maintenance` · `/maintenance/<mid>` | `POST` / `DELETE` | Maintenance windows (suppress SOC notifications) |
| `/automation/requests` · `<rid>/decision` · `<rid>/execute` | `POST` | Request → approve/reject → typed-confirm execute |
| `/users` · `/users/<uid>` · `/prefs/<key>` | `GET` / `POST` / `PUT` / `DELETE` | User & role CRUD (admin); per-user layouts/preferences |
| `/analyst/summarize` · `/config-baseline/opnsense` | `POST` | On-demand summary & OPNsense config baseline snapshot |

### Security Operations Center (`/api/soc`, `app/infra/sec/api.py`)
| Route | Methods | Purpose |
| :--- | :--- | :--- |
| `/page/<name>` | `GET` | Section data for each SOC subpage |
| `/events` · `/events/<eid>` · `/events/status` · `/hunt` · `/export` | `GET` / `POST` | Query `sec_events`, inspect/classify, threat hunting, export |
| `/searches` · `/searches/<sid>` | `POST` / `DELETE` | Saved hunting searches |
| `/incidents` · `/incidents/<iid>` | `GET` / `POST` | List/inspect/update SOC correlated incidents |
| `/suppressions` · `/suppressions/<sid>` | `POST` / `DELETE` | Manage SOC rule/entity suppressions |
| `/devices/<mac>` · `/devices-bulk` · `/endpoint/<name>` | `GET` / `POST` | Device classification/profile & endpoint detail |
| `/dns/client/<ip>` · `/dns/domain/<domain>` | `GET` | Per-client DNS history (operator+) & domain analytics |
| `/zeek/host/<ip>` · `/zeek/flow/<cid>` · `/network/host/<ip>` | `GET` | Zeek host/flow drill-downs & host network summary |
| `/vulns/status` · `/snapshots/<sid>` · `/hostinv/<name>` | `GET` / `POST` | Vulnerability triage, config drift snapshots, host inventory |
| `/intel/lookup` · `/intel/fetch/<name>` | `POST` | Manual IOC lookup & threat-intel feed refresh |
| `/settings` · `/settings/keys` | `GET` / `POST` | SOC settings (WAN/additional rules, networks, feeds, retention) & encrypted API keys |
| `/digests` · `/digests/<did>` · `/digests/run` | `GET` / `POST` | Weekly security digests |
| `/backup-check` · `/backup-check/run` | `GET` / `POST` | Nightly backup restore verification check |

---

## 14. Complete Adapter Registry & Default Poll Intervals

![sec14-adapter-registry.png](./assets/sec14-adapter-registry.png)

Defined in `app/infra/adapters.py` (plus `tpot` in `app/infra/tpot.py`). Override any adapter's poll interval in **Integrations** or with `INFRA_POLL_<NAME>=<seconds>` (clamped to `15s–86400s`).

| Adapter Name | Title | Default Poll | Transport / Auth |
| :--- | :--- | :---: | :--- |
| `opnsense` | OPNsense (extended) | `60s` | HTTPS REST · Basic (API key/secret) |
| `proxmox` | Proxmox VE (extended) | `300s` | HTTPS REST · `PVEAPIToken` |
| `docker` | Docker (read-only socket proxy) | `120s` | HTTP · `tecnativa/docker-socket-proxy` (`POST=0, EXEC=0`) |
| `dns_probe` | DNS resolver probes | `60s` | Direct UDP/TCP DNS queries |
| `pihole1` / `pihole2` | Pi-hole #1 / #2 | `120s` | HTTPS REST · App Password (combined CA bundle) |
| `weewx` | WeeWX weather station | `300s` | HTTP JSON (excluded from health score) |
| `homeassistant` | Home Assistant | `120s` | HTTP REST · Long-lived token (excluded from health score) |
| `wazuh` | Wazuh manager + indexer | `120s` | HTTPS REST · RBAC user |
| `netalertx` | NetAlertX | `300s` | HTTP REST · Bearer token (`/devices`, `/health`, `/events/recent`) |
| `semaphore` | Ansible Semaphore | `300s` | HTTP REST · API token |
| `netbox` | NetBox | `900s` | HTTP REST · Read-only token |
| `plex` | Plex Media Server(s) | `120s` | HTTP · Optional `X-Plex-Token` |
| `service_checks` | HTTP service checks | `60s` | HTTP/HTTPS + DNS/TCP/TLS timing phases |
| `nextcloud` | Nextcloud | `300s` | HTTP status endpoint |
| `breeze` | Breeze RMM | `300s` | HTTPS Partner API · `X-API-Key` (`brz_sp_…`) |
| `llamacpp` | llama.cpp server | `30s` | HTTP · Optional API key |
| `openwebui` | Open WebUI | `120s` | HTTP · Optional API key |
| `gpu_exporter` | GPU exporter (DCGM / nvidia) | `30s` | HTTP Prometheus metrics |
| `tls_inventory` | TLS certificate inventory | `3600s` | Direct TLS handshake inspection |
| `nut` | UPS (NUT) | `60s` | TCP port `3493` (read-only) |
| `nas_snmp` / `nas2_snmp` | NAS / Backup NAS (SNMP) | `60s` | SNMP v1/v2c/v3 (GET/GETNEXT/GETBULK only; no SET) |
| `pve_sensors` | Proxmox temperatures (SSH) | `300s` | Read-only SSH |
| `zeek` | Zeek network sensor (SSH) | `60s` | Restricted read-only SSH key (pinned `SHA256:` host key) |
| `nas_rsync` | NAS rsync jobs (SSH) | `300s` | Restricted read-only SSH key (`collect.sh`) |
| `config_backups` | Config backups (weekly) | `900s` | Local JSON file (`config_backup_status.json`) |
| `backup_verify` | Backup restore tests (weekly) | `900s` | Local status/result data |
| `crowdsec` | CrowdSec LAPI | `120s` | HTTP · Bouncer key |
| `opencanary` | Deception grid (OpenCanary) | `60s` | HTTP JSON feed · Optional bearer |
| `image_scans` | Container image scan (Trivy) | `3600s` | HTTP JSON report |
| `tpot` | T-Pot Honeypot (Elasticsearch) | `300s` | Live read-only Elasticsearch queries |
| `custom_<slug>` | Custom HTTP / SNMP / TCP | `120s` | User-defined via **Integrations → Add a service** |

---

## 15. Environment Variables Reference (`.env.example`)

![sec15-environment-variables.jpg](./assets/sec15-environment-variables.jpg)

| Group | Variables |
| :--- | :--- |
| **Core & Runtime** | `TZ`, `DASHBOARD_REFRESH_SECONDS` (`60`), `VERIFY_TLS`, `HISTORY_DB_PATH`, `HISTORY_RETENTION_DAYS` (`0` = forever), `HISTORY_PAYLOAD_DAYS` (`7`), `DASHBOARD_ADMIN_USER`, `DASHBOARD_ADMIN_PASSWORD`, `DASHBOARD_ADMIN_NAME`, `DASHBOARD_SECRET_KEY`, `DASHBOARD_SESSION_SECURE` |
| **Core Connectors** | `PRTG_BASE_URL`, `PRTG_USERNAME`, `PRTG_PASSHASH`, `PRTG_DEVICE_ID`, `PRTG_GROUP_ID`, `PROXMOX_BASE_URL`, `PROXMOX_REALM`, `PROXMOX_USER`, `PROXMOX_TOKEN_ID`, `PROXMOX_TOKEN_SECRET`, `OMADA_BASE_URL`, `OMADA_CLIENT_ID`, `OMADA_CLIENT_SECRET`, `OMADA_OMADAC_ID`, `OMADA_SITE_ID`, `OPNSENSE_ENABLED`, `OPNSENSE_BASE_URL`, `OPNSENSE_API_KEY`, `OPNSENSE_API_SECRET`, `OPNSENSE_VERIFY_TLS`, `OPNSENSE_NAME` |
| **Infra Platform** | `INTEGRATION_ALLOWED_CIDRS`, `INTEGRATION_SECRET_KEY`, `INFRA_COLLECTOR` (`on`/`off`), `INFRA_ADAPTER_TIMEOUT` (`90`), `INFRA_BACKUP_RPO_HOURS` (`24` default), `INFRA_BACKUP_RPO_OVERRIDES` (e.g. `<VMID>:<HOURS>`), `INFRA_BACKUP_EXCLUDED_VMIDS` (e.g. `<EXEMPT_VMID>`), `INFRA_METRIC_RETENTION_DAYS` (`90`), `INFRA_ROLLUP_15M_DAYS` (`120`), `INFRA_ROLLUP_1H_DAYS` (`730`), `INFRA_PVE_SMART_SECONDS` (`3600`), `INFRA_EVENT_RETENTION_DAYS` (`0`), `INFRA_FINDING_CLEAR_SECONDS` (`900`), `INFRA_FINDING_FLAP_CLEAR_SECONDS` (`7200`), `INFRA_FINDING_REOPEN_QUIET_SECONDS` (`3600`), `INFRA_DOCKER_EPHEMERAL_PATTERNS` (`labdash-*,lab-control-*,lcprev*`), `OPNSENSE_STATE_JUMP_MIN` (`20000`), `AUTOMATION_TWO_PERSON` |
| **Adapters** | `DOCKER_PROXY_URL`, `DOCKER_HOST_LABEL`, `DOCKER_HOST_IP`, `DNS_PROBE_SERVERS`, `DNS_PROBE_NAMES`, `PIHOLE1_URL`, `PIHOLE1_APP_PASSWORD`, `PIHOLE2_URL`, `PIHOLE2_APP_PASSWORD`, `PIHOLE_VERIFY_TLS`, `WEEWX_URL`, `NEXTCLOUD_URL`, `BREEZE_URL`, `BREEZE_API_KEY`, `PLEX_SERVERS`, `PLEX_TOKEN`, `INFRA_SERVICE_CHECKS`, `INFRA_TLS_TARGETS`, `HOMEASSISTANT_URL`, `HOMEASSISTANT_TOKEN`, `HOMEASSISTANT_SERVER_ROOM_REGEX`, `WAZUH_API_URL`/`USER`/`PASSWORD`, `WAZUH_INDEXER_URL`/`USER`/`PASSWORD`, `WAZUH_VERIFY_TLS`, `NETALERTX_API_URL`/`TOKEN`, `SEMAPHORE_URL`/`API_TOKEN`, `LLAMACPP_URL`/`API_KEY`, `OPENWEBUI_URL`/`API_KEY`, `GPU_EXPORTER_URL`, `NETBOX_URL`/`TOKEN`, `NUT_HOST`/`PORT`/`USERNAME`/`PASSWORD`, `NAS_SNMP_*`, `NAS2_SNMP_*`, `INFRA_RSYNC_FRESH_HOURS` (`26`), `INFRA_RSYNC_MIN_COVERAGE_PCT` (`5`), `CROWDSEC_LAPI_URL`/`KEY`, `OPENCANARY_EVENTS_URL`/`TOKEN`, `TRIVY_REPORT_URL`, `HEALTHCHECKS_PING_URL`/`INTERVAL`, `NTFY_URL`, `ZEEK_HOST`/`HOST_KEY`/`USER`/`PORT`/`KEY_FILE`/`DB_MAX_MB`/`FLOWS_PER_HOUR` |
| **SOC & Misc** | `SOC_ABUSECH_AUTH_KEY`, `SOC_OTX_API_KEY`, `SOC_ABUSEIPDB_KEY`, `SOC_ABUSEIPDB_DAILY` (`500`), `SOC_OPN_AUTH_SECONDS` (`120`), `SOC_OPN_CONFIG_SECONDS` (`600`), `SOC_OPN_FLOW_SECONDS` (`300`), `SOC_PVE_LOG_SECONDS` (`120`), `SOC_PIHOLE_MAX_ROWS` (`5000`), `SOC_DIGEST_AT` (`08:00`), `DB_BACKUP_HOST_DIR`, `SOURCE_LINKS_FILE`, `WAZUH_DASHBOARD_PATTERN`, `CONTAINER_LINKS_FILE`, `CONFIG_BACKUP_STATUS_FILE`, `CONFIG_BACKUP_MAX_AGE_H` (`216`) |

---

## 16. SOC Detection Modules, Thresholds & Blind Spots

![sec16-soc-thresholds-blind-spots.jpg](./assets/sec16-soc-thresholds-blind-spots.jpg)

From `docs/SOC.md` and `app/infra/sec/`:

| Detection Family | Exact Trigger Logic |
| :--- | :--- |
| **Device Events (`device_*`)** | New device, retired device returns, flagged device present, unreviewed device on protected network, first sighting on another mapped VLAN (`<VLAN_A>=<NAME_A>`, `<VLAN_B>=<NAME_B>`, `<VLAN_C>=<NAME_C>`), duplicate IP, hostname on a new MAC, unusual hour (≥ 72 observed hours) |
| **Internal Network** | `net_internal_scan` (≥ 20 destination ports or ≥ 12 hosts blocked from one internal source) · `net_lateral` (admin ports on ≥ 4 internal hosts across segments in 1 h) · `net_mgmt_access` (blocked management attempt from non-admin host) · `net_rogue_dhcp` (DHCP reply not from firewall) · `flow_volume` (sustained NetFlow source-volume deviation) |
| **DNS Security** | `dns_nxdomain` (≥ 50 NXDOMAIN, ≥ 50%, ≥ 15 distinct non-local names) · `dns_tunneling` (long or TXT-heavy names) · `dns_dga` (random-looking failing names) · `dns_dot` (port `853`) · `dns_beaconing` (periodic lookups) |
| **Auth Baseline** | Public-IP login success = `high`; new private source for account/host after 7-day learning = `low` (or `info` if admin host). Self-check `auth_selfcheck()` verifies no rejected Wazuh login is ever stored as `auth_success` |
| **Retention Defaults** | Events: `90d` (open-incident events kept) · DNS: `14d` (daily per-client counts only) · Firewall log: `30d` · Flows: `30d` · Config snapshots: `365d` |

### Known Visibility Blind Spots
- Suricata runs in PCAP live mode (alert-only signature IDS) on WAN interfaces only (`<WAN1_IFACE>` and `<WAN2_IFACE>`). Routed **inter-VLAN (east-west)** traffic is inspected at L7 by **Zenarmor** (polled every 5 min into `sec_events` for threats and policy blocks; 14-day retention on Zenarmor, 90 days in Lab Control), though Zenarmor does not provide Suricata signature-based packet IDS between VLANs.
- Same-VLAN traffic never traverses OPNsense — intra-VLAN scans, lateral movement, and rogue DHCP are invisible to firewall logs.
- DoH and hard-coded external resolvers bypass Pi-hole visibility.
- OPNsense Insight captures internal interfaces only (no WAN source attribution for DDoS correlation).
- Older Greenbone indexed findings include stopped/interrupted reports and exclude findings below the exporter's QoD threshold.

---

## 17. Operations, Backfill, Testing & Rollback Runbook

![sec17-operations-runbook.jpg](./assets/sec17-operations-runbook.jpg)

```bash
# 1. Backfill Proxmox RRD history into the hourly rollup tier (safe to repeat)
docker compose exec custom-lab-dashboard python -c "from infra import backfill; print(backfill.proxmox())"

# 2. Dry-run Breeze alert lifecycle reconciliation (read-only)
docker exec custom-lab-dashboard python -m infra.breeze_lifecycle

# 3. Reset a locked-out user's 2FA (TOTP)
docker compose exec custom-lab-dashboard python -c "import storage; print(storage.twofa_reset_for_username('USERNAME'))"

# 4. Undo Compendium front-matter backfill
docker compose exec custom-lab-dashboard python -c "import kb_tools; print(kb_tools.undo_frontmatter_backfill())"

# 5. Run unit test suites in an isolated throwaway container
cd /opt/custom-lab-dashboard
docker run --rm --user 1000:1000 -e HISTORY_DB_PATH=/tmp/t.sqlite -e INFRA_COLLECTOR=off \
  -v "$PWD/app:/app:ro" -w /app custom-lab-dashboard-custom-lab-dashboard \
  python -m unittest -v tests.test_infra

# 6. Regenerate Pi-hole + certifi CA bundle after image or CA update
image_id=$(docker inspect --format '{{.Image}}' custom-lab-dashboard)
docker run --rm --network none --entrypoint python "$image_id" -c 'import certifi,sys; sys.stdout.buffer.write(open(certifi.where(), "rb").read())' > data/certs/requests-ca-bundle.new
printf '\n' >> data/certs/requests-ca-bundle.new
cat data/certs/pihole1-ca.crt data/certs/pihole2-ca.crt >> data/certs/requests-ca-bundle.new
chmod 644 data/certs/requests-ca-bundle.new && mv data/certs/requests-ca-bundle.new data/certs/requests-ca-bundle.pem
docker compose up -d --no-deps --no-build custom-lab-dashboard
```

> [!TIP]
> **Other test modules in `app/tests/`:** `test_history`, `test_kb`, `test_kb_tools`, `test_kb_purge`, `test_nas`, `test_nas2`, `test_snmp`, `test_storage_metrics`, `test_twofactor`, `test_analytics`, `test_performance`, `test_audit_fixes`, `test_breeze_lifecycle`, `test_soc`, `test_soc_extras`, `test_soc_observations`, `test_wan_detections`, `test_tpot`, `test_zeek`, `test_greenbone`, `test_proxmox_completeness`, `test_config_backups`, and `test_backup_verify`.
> 
