# Cloud Monitoring & Alerting Lab (Prometheus + Grafana)

![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-v3.5.0-E6522C?logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-12.1.0-F46800?logo=grafana&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)

A self-contained, containerized multi-site observability lab running **Prometheus**, **Grafana**, and a synthetic **Python metrics generator** locally via Docker Compose. No cloud account or live hosts required.

This lab simulates monitoring **Zero Trust Network Access (ZTNA)** connectors across multiple cloud sites (`site-tor1` on DigitalOcean, `site-tor2` on AWS), with pre-provisioned Grafana dashboards and Prometheus alert rules designed to catch **degraded** and **silent (dead-man's switch)** telemetry targets.

---

## Architecture

┌─────────────────────────┐      scrape /metrics      ┌─────────────────────────┐
│  generator (Python)     │ ◄──────────────────────── │  Prometheus (v3.5.0)    │
│  user: 65534:65534      │   8 endpoints (node +     │  Port: 127.0.0.1:9190   │
│  read_only: true        │   connector metrics)      │  alerts.rules.yml       │
└─────────────────────────┘                           └───────────┬─────────────┘
│ datasource
▼
┌─────────────────────────┐
│  Grafana (12.1.0)       │
│  Port: 127.0.0.1:3300   │
│  Pre-loaded dashboards  │
└─────────────────────────┘


### Key Security & DevSecOps Details
* **Least-Privilege Generator Container:** Runs as non-root `65534:65534` (`nobody`) with a `read_only: true` root filesystem.
* **Loopback-Only Binding:** Prometheus (`9190`) and Grafana (`3300`) bind exclusively to `127.0.0.1`.
* **Secrets Hygiene:** `GRAFANA_ADMIN_PASSWORD` is injected via an untracked `.env` file (`.gitignore`d). Anonymous access and user sign-ups are disabled.
* **Dashboards-as-Code:** Grafana datasources and dashboards (`cah_sites_overview.json`, `cah_droplet_health.json`) are provisioned automatically via read-only volume mounts.

---

## Quick Start

### 1. Create `.env`
Set a strong password (placeholder values like `admin` or `password` are not recommended):

**PowerShell (Windows):**
```powershell
"GRAFANA_ADMIN_PASSWORD=YourStrongPass!2026#" | Out-File -FilePath .env -Encoding ascii
Bash (Linux/macOS):

Bash
echo "GRAFANA_ADMIN_PASSWORD=YourStrongPass!2026#" > .env
2. Start the Stack
Bash
docker compose up -d
docker compose ps
3. Open the Interfaces
Prometheus Targets: http://127.0.0.1:9190/targets

Prometheus Alerts: http://127.0.0.1:9190/alerts

Grafana: http://127.0.0.1:3300 (Username: admin | Password: from .env)

## Screenshots

### 1. Prometheus Target Health (8/8 UP)
All `twingate-ztna` connector and node-exporter endpoints scraped across `site-tor1` and `site-tor2`:
![Prometheus Target Health](docs/images/prometheus-targets.png)

### 2. Prometheus Alert Rules (`alerts.rules.yml`)
Automated detection rules for complete site silence (`CloudSiteSilent`, severity: `page`) and partial loss (`CloudSiteDegraded`, severity: `warn`):
![Prometheus Alert Rules](docs/images/prometheus-alerts.png)

### 3. Grafana Overview Dashboard
Pre-provisioned `cah_sites_overview.json` dashboard (displays live target states and site reachability):
![Grafana Dashboard](docs/images/grafana-dashboard.png)

Failure Simulation (Dead-Man's Switch Drill)
Test how the stack detects a silent telemetry agent or failed site:

Bash
# Stop the metrics generator
docker compose stop generator
Refresh http://127.0.0.1:9190/targets — targets flip from UP to DOWN.

Refresh http://127.0.0.1:9190/alerts — CloudSiteSilent / CloudSiteDegraded transition from Inactive → Pending → Firing.

Check Grafana (http://127.0.0.1:3300) to observe the telemetry gap.

Restore or tear down cleanly:

Bash
# Restore the generator
docker compose start generator

# Tear down containers, network, and volumes
docker compose down -v
Planned Extensions
[ ] Add Alertmanager container with Discord/Slack webhook routing for CloudSiteSilent.

[ ] Integrate real node_exporter / cAdvisor targets from isolated CVE testing labs.

[ ] Add GitHub Actions CI running promtool check config and promtool check rules on every push.

[ ] Document incident response runbooks for degraded vs. silent site alerts.

Attribution
This standalone lab is adapted from the synthetic monitoring demo in chiefgyk3d/clouds-against-humanity (labs/demo-monitoring/ and dashboards/), refactored to run independently with local dashboard mounts for hands-on cloud monitoring, alerting, and DevSecOps practice.

Author
Ken Cherian — github.com/kencherian