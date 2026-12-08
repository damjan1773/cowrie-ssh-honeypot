# Cowrie SSH Honeypot with ELK Dashboard

An internet-facing SSH honeypot that captures real-world attack traffic and analyzes it through an Elasticsearch + Kibana pipeline. Deployed on a hardened Linux VPS, it recorded **over 10,000 attack sessions from 312 unique IP addresses in about 3.5 days**.

The project covers the full pipeline: expose a decoy service, capture attacker behavior, ship the logs into a SIEM-style stack, enrich them with GeoIP, and visualize the results on a dashboard.

---

## Architecture

```mermaid
graph LR
    A[Internet attackers] -->|port 22| B[VPS firewall ufw]
    B -->|redirect 22 to 2222| C[Cowrie SSH honeypot]
    C -->|cowrie.json| D[Filebeat]
    D -->|GeoIP ingest pipeline| E[Elasticsearch]
    E --> F[Kibana dashboard]
    G[Admin] -.->|SSH on hidden port, key only| B
    H[Analyst browser] -.->|SSH tunnel| F
```

Everything runs on a single VPS. Attackers hit port 22 and land in the Cowrie honeypot; the real admin SSH lives on a non-standard high port. Elasticsearch and Kibana are bound to localhost and reached only through an SSH tunnel, so the analytics stack is never exposed to the internet.

---

## Stack

Single VPS (2 vCPU / 4 GB RAM, Ubuntu Server 24.04):

- **Cowrie** – SSH honeypot with an emulated shell that records every attacker action as JSON
- **Elasticsearch** – storage and search for the captured events
- **Kibana** – dashboard (GeoIP attacker map, top credentials, timeline)
- **Filebeat** – ships `cowrie.json` into Elasticsearch
- **GeoIP ingest pipeline** – enriches each source IP with country and coordinates

---

## Setup summary

1. **Hardened the VPS:** created a non-root admin user, moved the real SSH to a non-standard high port, enforced key-only authentication, disabled root login, and set up a `ufw` firewall.
2. **Deployed Cowrie** as an unprivileged service. Port 22 is redirected to Cowrie's listener (2222) so the whole internet hits the decoy, while admin access stays on the hidden port.
3. **Installed ELK** with Elasticsearch and Kibana bound to localhost, security tuned for a single-node analysis box, heap sized for a small server, plus swap to stay stable on 4 GB.
4. **Built the pipeline:** Filebeat parses Cowrie's JSON logs, a GeoIP ingest pipeline maps every source IP, and the data lands in daily `cowrie-*` indices with `geoip.location` mapped as a geo_point for the map.
5. **Made it resilient:** Cowrie runs under systemd and auto-starts on boot, so the honeypot collects 24/7 unattended.

---

## Findings (collected over ~3.5 days)

| Metric | Value |
|---|---|
| Attack sessions | 10,199 |
| Unique source IPs | 312 |
| Login attempts | 7,788 |
| File download attempts | 446 |

> Note on login success: Cowrie accepts most credentials by design, so it can let attackers "in" and record what they do next. The near-total success rate reflects the honeypot's design, not a real compromise.

### Top source countries

| Country | Events |
|---|---|
| United States | 54,587 |
| China | 37,028 |
| Romania | 33,138 |
| Bulgaria | 23,896 |
| United Kingdom | 4,114 |
| Vietnam | 1,112 |

### Top usernames tried

`root` dominates by a wide margin (5,926), followed by `admin`, `ubuntu`, `user`, `deploy`, `debian`, `administrator`, `test`, `backup`, and `oracle`.

### Top passwords tried

| Password | Count |
|---|---|
| 123456 | 158 |
| 123 | 78 |
| 1234 | 77 |
| sanctum2026! | 64 |
| password | 58 |
| 12345 | 55 |
| 12345678 | 55 |
| admin | 50 |
| root | 42 |
| qwerty | 23 |

Most attempts are trivial defaults, but a few stand out as specific botnet credentials (`sanctum2026!`, `P@ssw0rd`, `admin123`), which hints at identifiable automated campaigns.

### Top attacker IPs

A small number of hosts drive most of the traffic, consistent with botnets and mass scanners:

| Source IP | Events |
|---|---|
| 8.137.150.84 | 37,022 |
| 92.118.39.77 | 26,114 |
| 80.94.92.179 | 21,154 |
| 195.178.110.217 | 14,119 |
| 2.57.122.209 | 11,481 |

### Observations

- The traffic is overwhelmingly automated: the single busiest IP alone accounts for ~37k events.
- `root` plus weak and default passwords dominate, which is exactly why key-only SSH and credential policy matter.
- 446 file-download attempts show attackers trying to pull second-stage payloads (malware) after gaining access, a natural next target for deeper analysis.

---

## Screenshots

See the `screenshots/` folder: the GeoIP attacker map, top source countries, top credentials, and the attack timeline.

---

## What I learned

- Deploying and hardening an internet-facing Linux server: SSH hygiene, firewall, least privilege, auto-start services
- How an SSH honeypot works and how to run it safely (unprivileged process, port redirect, isolation)
- Building a log pipeline: Filebeat into Elasticsearch, ingest pipelines, GeoIP enrichment, and index mapping (geo_point)
- Kibana data views and dashboards, and reading real attacker telemetry
- Running ELK on constrained hardware: heap tuning, swap, and keeping the stack private behind localhost and an SSH tunnel

---

## Security and ethics

Cowrie is an emulated environment, so attackers never reach a real shell or real data, and the host holds nothing sensitive. The analytics stack is bound to localhost and reached only through an SSH tunnel. The honeypot was deployed on my own VPS to study real attack patterns responsibly.

---

## Next steps

- Analyze post-login commands and any captured malware samples
- Map observed activity to MITRE ATT&CK
- Cross-reference attacker IPs with threat-intelligence feeds such as AbuseIPDB
