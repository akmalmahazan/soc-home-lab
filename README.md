# 🛡️ SOC Home Lab — Wazuh SIEM + n8n SOAR + Suricata IDS

A home-built Security Operations Center (SOC) that automatically **detects cyber attacks**, enriches them with **threat intelligence**, and sends **real-time alerts to Telegram** — with no manual work. Now with **network-level detection** via Suricata.

I built this from scratch to understand how real security teams detect and respond to attacks, not just read about it.

![Brute force detected in Wazuh](screenshots/09-brute-force-detected.png)

---

## 📌 Overview

This lab recreates how a real SOC works, using free and open-source tools:

- A **SIEM** (Wazuh) detects attacks from system logs
- A **network IDS** (Suricata) detects attacks from network traffic
- A **SOAR** tool (n8n) automates the response
- A **threat intel** API (AbuseIPDB) checks if the attacker is a known bad actor
- **Telegram** delivers instant alerts to my phone

When an attack happens on the monitored machine, the entire chain runs by itself.

---

## 🏗️ Architecture

```
┌──────────────┐     attacks      ┌───────────────────┐
│  Kali Linux  │ ───────────────► │  Ubuntu Endpoint  │
│  (attacker)  │                  │  Wazuh agent +    │
└──────────────┘                  │  Suricata IDS     │
                                  └─────────┬─────────┘
                                   logs +   │  network alerts
                                            ▼
                                  ┌───────────────────┐
                                  │   Wazuh Server    │
                                  │      (SIEM)       │
                                  └─────────┬─────────┘
                                            │ level 7+ alerts
                                            ▼
                                  ┌───────────────────┐
                                  │        n8n        │
                                  │      (SOAR)       │
                                  └─────────┬─────────┘
                                   enrich   │   notify
                          ┌─────────────────┴─────────────────┐
                          ▼                                    ▼
                  ┌──────────────┐                    ┌──────────────┐
                  │  AbuseIPDB   │                    │   Telegram   │
                  │(threat intel)│                    │    (alert)   │
                  └──────────────┘                    └──────────────┘
```

The automation workflow in n8n:

![n8n workflow](screenshots/03-n8n-workflow.png)

---

## 🧰 Tech Stack

| Component | Tool | Role |
|-----------|------|------|
| SIEM | Wazuh 4.14 | Detects attacks from logs |
| Network IDS | Suricata 8 | Detects attacks from network traffic |
| SOAR | n8n (Docker) | Automates the response |
| Threat Intel | AbuseIPDB | Checks attacker IP reputation |
| Alerting | Telegram Bot | Delivers notifications |
| Endpoint | Ubuntu Server | Monitored "victim" machine |
| Attacker | Kali Linux | Runs the attack simulations |

---

## ⚙️ How It Works

1. The **Wazuh agent** on Ubuntu reads system logs (`/var/log/auth.log`, Apache logs) and **Suricata's** alerts (`eve.json`).
2. The **Wazuh server** analyses them and raises an alert when one matches a rule.
3. Alerts of **level 7 or higher** trigger a custom integration script (`custom-n8n`).
4. The script forwards the alert to **n8n** through a webhook.
5. n8n **filters** the alert, looks up the attacker IP on **AbuseIPDB**, and **throttles** repeats.
6. A clean, readable alert is sent to **Telegram**:

![Telegram alert](screenshots/04-telegram-alert.png)

---

## 🎯 Attacks Simulated

| # | Attack | Tool | Detected by |
|---|--------|------|-------------|
| 1 | Port scan (reconnaissance) | Nmap | **Suricata** (network IDS) |
| 2 | SSH brute force | Hydra | Wazuh (rule 5763, level 10) |
| 3 | SSH brute force | Metasploit | Wazuh (PAM rule) |
| 4 | SSH brute force | Medusa | Wazuh (max-auth rule) |
| 5 | Web vulnerability scan | Nikto | Wazuh (web attack rules) |

Wazuh automatically maps each attack to **MITRE ATT&CK** techniques:

![MITRE ATT&CK mapping](screenshots/11-mitre-attack-mapping.png)

---

## 🌐 Network Detection with Suricata (Before vs After)

A key lesson from this lab: a **host-based SIEM can't see a quiet network scan**, because a port scan leaves no log entry for Wazuh to read.

**Before Suricata:** running an Nmap scan against the endpoint produced **no alert** in Wazuh.

**After adding Suricata:** the same scan is caught immediately. Suricata watches raw network packets, writes alerts to `eve.json`, and the Wazuh agent forwards them into the pipeline.

![Suricata detects the Nmap scan](screenshots/15-suricata-detects-nmap.png)

This is the difference between **host-based** and **network-based** detection — a real SOC needs both for full coverage.

---

## 💡 Key Findings

- **Host-based vs network detection:** Wazuh caught login and web attacks but was blind to the Nmap port scan. Adding Suricata (network IDS) closed that gap.
- **Alert fatigue is real:** a single Nikto scan generated **8,000+ alerts** and flooded Telegram. I added **IP-based rate-limiting** in n8n, bringing it down to ~2 alerts per attack.
- **Resource tuning:** loading Suricata's full 53k-rule set exhausted the VM's memory, so I tuned the ruleset to fit the lab's resources — a real trade-off between coverage and performance.
- **MITRE ATT&CK mapping:** Wazuh automatically mapped the attacks to techniques such as Brute Force (T1110) and Password Guessing.

The Nikto alert flood, and the throttle (a small n8n Code node) that solved it:

![Alert fatigue flood](screenshots/12-alert-fatigue-flood.png)

---

## 🚀 Roadmap

- [x] Add **Suricata** (network IDS) to catch port scans and network-level attacks ✅
- [ ] Add **pfSense** firewall/gateway with edge IDS/IPS and network segmentation
- [ ] Forward Suricata alerts all the way to Telegram (custom Wazuh rule + n8n field mapping)
- [ ] Use **Atomic Red Team** for automated, MITRE-mapped attack simulation
- [ ] Add **YARA** rules for malware detection
- [ ] Add a **Windows endpoint** with **Sysmon** for richer Windows telemetry

---

## 📚 What I Learned

- How a **SIEM**, a **network IDS**, and a **SOAR** tool work together in a real detection-and-response pipeline
- The difference between **host-based** and **network-based** detection, and why you need both
- Writing a **custom integration** and **custom detection rules**
- **Threat intelligence enrichment** using a real API
- Hands-on **Linux** (permissions, services, SSH), **Docker**, and **Suricata** tuning
- Why **alert tuning** matters — by running into alert fatigue and resource limits myself

---

## 📸 Screenshots

All screenshots are in the [`screenshots/`](screenshots/) folder:

| File | Shows |
|------|-------|
| `01-wazuh-overview.png` | Wazuh dashboard overview |
| `02-agent-active.png` | Monitored endpoint connected |
| `03-n8n-workflow.png` | The SOAR automation workflow |
| `04-telegram-alert.png` | Automated Telegram alert |
| `05-nmap-scan.png` | Nmap port scan (Kali) |
| `06-nmap-not-detected.png` | Host-based SIEM blind spot (before Suricata) |
| `07-metasploit-bruteforce.png` | Metasploit SSH brute force |
| `08-medusa-bruteforce.png` | Medusa SSH brute force |
| `09-brute-force-detected.png` | Brute force detected in Wazuh |
| `10-nikto-webscan.png` | Nikto web vulnerability scan |
| `11-mitre-attack-mapping.png` | MITRE ATT&CK technique mapping |
| `12-alert-fatigue-flood.png` | Alert flood (before throttling) |
| `13-throttle-code.png` | The rate-limiting fix in n8n |
| `14-suricata-running.png` | Suricata IDS running on the endpoint |
| `15-suricata-detects-nmap.png` | Suricata catches the Nmap scan (after) |
| `16-suricata-dashboard.png` | Suricata alerts in the Wazuh dashboard |

---

## ⚠️ Disclaimer

This is a learning lab built on **isolated virtual machines that I own**. Every attack was performed against **my own systems**. Never attack systems you do not have explicit permission to test.
