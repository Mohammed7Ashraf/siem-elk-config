# 🛡️ SIEM Configuration Project — ELK Stack

> **Security Information and Event Management** using the **ELK Stack** (Elasticsearch · Logstash · Kibana) + Filebeat for real-time threat detection, alerting, and security event analysis.

---

## 📋 Table of Contents

1. [Project Overview](#project-overview)
2. [Architecture](#architecture)
3. [Prerequisites](#prerequisites)
4. [Installation & Setup](#installation--setup)
5. [Configuration Walkthrough](#configuration-walkthrough)
6. [Use Cases Addressed](#use-cases-addressed)
7. [Dashboards](#dashboards)
8. [Alert Rules](#alert-rules)
9. [Testing the SIEM](#testing-the-siem)
10. [Troubleshooting](#troubleshooting)

---

## 🔍 Project Overview

This project sets up a full-featured SIEM solution using the open-source **ELK Stack**:

| Component       | Version | Role                                      |
|----------------|---------|-------------------------------------------|
| Elasticsearch  | 8.12.x  | Data storage, indexing, and search engine |
| Logstash       | 8.12.x  | Log ingestion, parsing, and enrichment    |
| Kibana         | 8.12.x  | Visualization, dashboards, and alerting   |
| Filebeat       | 8.12.x  | Lightweight log shipper on endpoints      |

### Key Security Use Cases
- 🔐 **Brute Force Detection** — SSH/RDP/Web login failures
- 🌐 **Network Anomaly Detection** — Unusual port scans, traffic spikes
- 🦠 **Malware Indicators** — Process anomalies, suspicious parent-child processes
- 👤 **Privileged Access Monitoring** — sudo/root usage, account changes
- 📊 **Compliance Reporting** — Audit log aggregation for PCI-DSS / ISO 27001
- 🚨 **Real-Time Alerting** — Email, Slack, PagerDuty integration

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    SIEM Data Flow                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  [Linux Servers]──┐                                         │
│  [Windows Hosts]──┤                                         │
│  [Firewalls]──────┤──► Filebeat ──► Logstash ──► Elasticsearch │
│  [Web Apps]───────┤         (5044)     (5044)      (9200)   │
│  [Network Devices]┘                                         │
│                                          │                  │
│                                          ▼                  │
│                                       Kibana                │
│                                        (5601)               │
│                                   [Dashboards]              │
│                                   [Alerting]                │
│                                   [SIEM App]                │
└─────────────────────────────────────────────────────────────┘
```

---

## ✅ Prerequisites

### System Requirements

| Resource | Minimum  | Recommended |
|----------|----------|-------------|
| CPU      | 4 cores  | 8+ cores    |
| RAM      | 8 GB     | 16+ GB      |
| Disk     | 50 GB    | 200+ GB SSD |
| OS       | Ubuntu 20.04+ / CentOS 8+ | Ubuntu 22.04 LTS |

### Software Dependencies
```bash
# Java (required for Elasticsearch/Logstash)
sudo apt install default-jdk -y

# Docker & Docker Compose (recommended deployment)
sudo apt install docker.io docker-compose -y

# curl, wget, git
sudo apt install curl wget git -y
```

---

## 🚀 Installation & Setup

### Option A: Docker Compose (Recommended)

```bash
# 1. Clone this repository
git clone https://github.com/YOUR_USERNAME/siem-elk-config.git
cd siem-elk-config

# 2. Set environment variables
cp .env.example .env
nano .env   # Edit passwords and hostnames

# 3. Increase vm.max_map_count (required for Elasticsearch)
sudo sysctl -w vm.max_map_count=262144
echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf

# 4. Start the stack
docker-compose up -d

# 5. Verify all containers are running
docker-compose ps

# 6. Access Kibana
open http://localhost:5601
# Default credentials: elastic / changeme (change immediately!)
```

### Option B: Manual Installation (Bare Metal)

```bash
# Import Elastic GPG key
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo gpg --dearmor -o /usr/share/keyrings/elasticsearch-keyring.gpg

# Add Elastic repository
echo "deb [signed-by=/usr/share/keyrings/elasticsearch-keyring.gpg] https://artifacts.elastic.co/packages/8.x/apt stable main" | sudo tee /etc/apt/sources.list.d/elastic-8.x.list

# Install all components
sudo apt update
sudo apt install elasticsearch logstash kibana filebeat -y

# Enable and start services
sudo systemctl enable --now elasticsearch logstash kibana filebeat
```

---

## ⚙️ Configuration Walkthrough

### 1. Elasticsearch Configuration
See: `elk-config/elasticsearch/elasticsearch.yml`

Key settings configured:
- Cluster name and node roles
- Network binding (localhost for security)
- Security/TLS enabled
- Index lifecycle management (ILM) for log rotation

### 2. Logstash Pipelines
See: `elk-config/logstash/conf.d/`

Pipelines configured:
- `01-syslog.conf` — Linux syslog parsing
- `02-windows-events.conf` — Windows Event Log parsing
- `03-firewall.conf` — Firewall/network log parsing
- `04-apache-nginx.conf` — Web server access/error logs
- `05-auditd.conf` — Linux audit daemon logs

### 3. Kibana Configuration
See: `elk-config/kibana/kibana.yml`

Features configured:
- SIEM / Security module enabled
- Saved dashboards auto-imported
- Alerting connectors (email, Slack)
- Space-based access control

### 4. Filebeat Setup
See: `elk-config/filebeat/filebeat.yml`

Modules enabled:
- `system` (syslog, auth)
- `auditd`
- `apache` / `nginx`
- `iptables`
- `osquery`

---

## 🎯 Use Cases Addressed

### UC-01: Brute Force Attack Detection
**Trigger:** >5 failed SSH login attempts from same IP within 60 seconds  
**Log Source:** `/var/log/auth.log` via Filebeat system module  
**Action:** Alert + auto-block IP via firewall rule  
**Dashboard:** "Authentication Failures" panel  

### UC-02: Privilege Escalation Detection
**Trigger:** `sudo` command usage by non-admin users OR new root login  
**Log Source:** auditd + syslog  
**Action:** High-priority alert to SOC team  
**Dashboard:** "Privileged Access" panel  

### UC-03: Network Port Scan Detection
**Trigger:** Single IP connecting to >15 distinct ports within 30 seconds  
**Log Source:** Firewall/iptables logs  
**Action:** Medium alert + IP flagged for monitoring  
**Dashboard:** "Network Threats" panel  

### UC-04: Malware / Suspicious Process Detection
**Trigger:** Known malware process names, or process spawned from unusual parent  
**Log Source:** auditd process execution events  
**Action:** Critical alert + endpoint isolation recommendation  
**Dashboard:** "Endpoint Security" panel  

### UC-05: Data Exfiltration Indicators
**Trigger:** Unusually large outbound data transfers (>500MB in 10 min)  
**Log Source:** Network flow logs / proxy logs  
**Action:** High alert + traffic blocked pending review  
**Dashboard:** "Data Loss Prevention" panel  

### UC-06: After-Hours Access
**Trigger:** Successful login between 22:00–06:00 local time  
**Log Source:** auth logs, VPN logs  
**Action:** Low alert logged for review  
**Dashboard:** "User Behavior Analytics" panel  

---

## 📊 Dashboards

Pre-built Kibana dashboards included:

| Dashboard Name              | Description                              |
|-----------------------------|------------------------------------------|
| `SIEM Overview`             | Executive summary of all security events |
| `Authentication Monitor`    | Login failures, brute force, account lockouts |
| `Network Threat Map`        | Geo-IP threat map, port scans, anomalies |
| `Endpoint Security`         | Process anomalies, file changes, malware |
| `Firewall Analytics`        | Allow/deny trends, top blocked IPs       |
| `Compliance Report`         | Audit trail for PCI-DSS/ISO 27001        |

Import dashboards:
```bash
# Via Kibana UI
# Stack Management → Saved Objects → Import → select dashboards/siem-dashboards.ndjson

# Via API
curl -X POST "localhost:5601/api/saved_objects/_import" \
  -H "kbn-xsrf: true" \
  -u elastic:YOUR_PASSWORD \
  --form file=@dashboards/siem-dashboards.ndjson
```

---

## 🚨 Alert Rules

Alert rules are defined in `alert-rules/` as both:
- Kibana Detection Rules (`.ndjson` format — importable)
- Documentation (`.md` files explaining each rule)

| Rule Name                   | Severity | MITRE ATT&CK          |
|-----------------------------|----------|-----------------------|
| SSH Brute Force             | High     | T1110 - Brute Force   |
| New Root Login              | Critical | T1078 - Valid Accounts|
| Port Scan Detected          | Medium   | T1046 - Network Scan  |
| Suspicious Cron Job Added   | High     | T1053 - Scheduled Task|
| Large Data Transfer         | High     | T1041 - Exfiltration  |
| New User Account Created    | Medium   | T1136 - Create Account|
| Firewall Rule Modified      | High     | T1562 - Impair Defenses|

---

## 🧪 Testing the SIEM

### Simulate a Brute Force Attack (Safe Test)
```bash
# Run from a test machine — NOT production
for i in {1..10}; do
  ssh invalid_user@TARGET_IP 2>/dev/null
  sleep 1
done
# → Should trigger "SSH Brute Force" alert in Kibana within 60 seconds
```

### Simulate Privilege Escalation
```bash
# On monitored host
sudo -u root id
# → Should appear in "Privileged Access" dashboard
```

### Verify Log Ingestion
```bash
# Check Elasticsearch indices
curl -u elastic:PASSWORD http://localhost:9200/_cat/indices?v

# Check Logstash pipeline stats
curl http://localhost:9600/_node/stats/pipelines?pretty
```

---

## 🔧 Troubleshooting

| Issue | Solution |
|-------|---------|
| Elasticsearch won't start | Check `vm.max_map_count` ≥ 262144 |
| Logstash pipeline errors | Check `/var/log/logstash/logstash-plain.log` |
| Filebeat not shipping | Run `filebeat test output` and `filebeat test config` |
| Kibana can't connect to ES | Verify `elasticsearch.hosts` in kibana.yml |
| High memory usage | Tune JVM heap in `jvm.options` files |

---

## 📄 License

MIT License — See `LICENSE` file.

## 👤 Author

Configured and documented as part of a SIEM deployment project.  
For questions, open a GitHub issue.
