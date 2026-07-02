# Incident Response Dashboard — INC-2026-0417

An interactive, single-file HTML dashboard simulating a small-scale cybersecurity incident: **credential brute force → lateral movement → attempted exfiltration**. Built as a SOC analyst training / portfolio exercise covering log analysis, IOC identification, and incident documentation.

**[View the live demo](#)** *(enable GitHub Pages — see below — and this link will work)*

![status](https://img.shields.io/badge/status-simulated--training--exercise-blue)
![stack](https://img.shields.io/badge/stack-HTML%2FCSS%2FJS-informational)

## What it does

The dashboard walks through a fictional incident end to end:

- **Kill chain view** — 6 clickable stages (Initial Access → Execution → C2 → Lateral Movement → Persistence → Exfiltration Attempt) that filter everything below them
- **Dual log views** — the same incident represented as both a Windows Event Log table (Event IDs, logon types, Sysmon events) and a normalized SIEM/CEF-style log, with a search/filter bar
- **Automatic IOC highlighting** — indicators (IPs, accounts, hostnames, service names, ports) are highlighted inline wherever they appear in the raw logs, plus a dedicated IOC reference grid
- **Incident summary** — executive summary, root cause, impact, and recommendations, written as a real IR report would be
- **Interactive containment checklist** — check off response actions (isolate host, disable account, block IP, remove persistence, etc.) and watch the incident status flip from `ACTIVE — UNCONTAINED` to `CONTAINED`

All hosts, IPs, and accounts are fictional. External IPs use the `203.0.113.0/24` range, reserved by [RFC 5737](https://datatracker.ietf.org/doc/html/rfc5737) for documentation and examples — nothing in this repo touches a real system.

## Scenario summary

| | |
|---|---|
| **Initial access** | RDP brute force against `jsmith` from `203.0.113.77` |
| **Execution** | Encoded PowerShell command on `WKS-FIN-07` |
| **C2** | Outbound beacon to `203.0.113.77:4444` |
| **Lateral movement** | Stolen `svc_helpdesk` credentials used to reach `SRV-FILE-02` |
| **Persistence** | Malicious service (`WinRMUpd`) + scheduled task (`SysHealthCheck`) |
| **Exfiltration attempt** | ~1.2GB outbound transfer to `203.0.113.77:443`, flagged by SIEM correlation rule |

## Tech

Plain HTML/CSS/JavaScript — no build step, no dependencies, no backend. One file, opens in any browser.

## Running it locally

```bash
git clone https://github.com/<your-username>/incident-dashboard.git
cd incident-dashboard
open index.html   # or just double-click it
```

## Hosting it on GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Under **Source**, select the `main` branch and `/ (root)` folder
4. Save — your dashboard will be live at `https://<your-username>.github.io/incident-dashboard/`

## Project structure

```
incident-dashboard/
├── index.html   # the dashboard (self-contained)
└── README.md
```

## Disclaimer

This is a **simulated training exercise**. All data is synthetic and generated for demonstration purposes. It is not connected to, and does not represent, any real incident, organization, or individual.
