# ELK Stack: Log Ingestion, Security Monitoring & Alerting

**Author:** Bhartibhoomi Rajkumar Kumani

This project implements a containerized, end-to-end log ingestion, parsing, visualization, and alerting pipeline using the **ELK Stack (Elasticsearch, Logstash, Kibana v8.13.4)** orchestrated with **Docker Compose**.

---

## Architecture Overview

1. **Log Source (`logs/auth.log`):** Simulated Linux SSH authentication logs containing normal logins and brute-force attack spikes.
2. **Logstash:** Reads `auth.log`, parses unstructured syslog lines into structured JSON using **Grok**, labels events with `event_action` (`failed_login` / `successful_login`), and aligns `@timestamp` with the event time.
3. **Elasticsearch:** Single-node instance storing parsed documents in the `auth-logs` index with persistent volume storage (`esdata`).
4. **Kibana:** Hosts the *SSH Security & Failed Logins Dashboard* (4 Lens visualizations) and the *High Failed Login Attempts Alert* rule.

---

## Project Structure

```text
elk-assignment/
├── docker-compose.yml
├── logstash/
│   └── pipeline/
│       └── logstash.conf
├── logs/
│   └── auth.log
└── README.md
```

---

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Windows/Mac) or Docker Engine + Docker Compose (Linux)
- *(Linux/WSL2 only)* Run once if Elasticsearch fails on startup:
  ```bash
  sudo sysctl -w vm.max_map_count=262144
  ```

---

## Quick Start

1. **Start the ELK stack:**
   ```bash
   docker compose up -d
   ```

2. **Verify containers are running (wait ~30–60 seconds):**
   ```bash
   docker compose ps
   ```

3. **Verify log ingestion in Elasticsearch:**
   Open `http://localhost:9200/auth-logs/_search?pretty&q=event_action:failed_login` in your browser or run:
   ```bash
   curl -s "http://localhost:9200/auth-logs/_search?pretty&q=event_action:failed_login"
   ```

4. **Access Kibana:**
   Open `http://localhost:5601`.

---

## Failed Login Detection & Alerting

### Log Parsing (Logstash)
- Raw SSH lines are split using a base `grok` pattern into `syslog_timestamp`, `hostname`, `program`, and `syslog_message`.
- Lines matching `Failed password` are parsed to extract `username`, `source_ip`, and `source_port`, then tagged with `event_action: failed_login`.
- The `date` filter maps `syslog_timestamp` to `@timestamp`.

### Kibana Dashboard (`SSH Security & Failed Logins Dashboard`)
- **Failed Login Attempts Over Time** (Vertical Bar Chart)
- **Total Failed Login Attempts (Last 24 Hours)** (Metric)
- **Top Source IP Addresses** (Horizontal Bar Chart)
- **Unusual Patterns / Spikes** (Stacked Bar Chart broken down by `source_ip.keyword`)

### Alert Rule (`High Failed Login Attempts Alert`)
- **Index:** `auth-logs`
- **KQL Query:** `event_action.keyword: "failed_login"`
- **Condition:** Count **IS ABOVE 4** (≥ 5 failed logins) within the **last 5 minutes**
- **Check Interval:** Every **1 minute**
- **Action Connector:** Local Server Log

---

## Simulate a Brute-Force Spike (Test the Alert)

### Windows (PowerShell)
```powershell
docker compose stop logstash
1..6 | ForEach-Object {
  $ts = Get-Date -Format "MMM dd HH:mm:ss"
  Add-Content -Path "logs\auth.log" -Value "`n$ts web-server sshd[888$_]: Failed password for root from 192.168.1.200 port 5000$_ ssh2"
}
docker compose start logstash
```

### Linux / Mac / Git Bash
```bash
for i in {1..6}; do
  echo "$(date '+%b %d %H:%M:%S') web-server sshd[888$i]: Failed password for root from 192.168.1.200 port 5000$i ssh2" >> logs/auth.log
done
```

---

## Stop the Stack

```bash
docker compose down
```