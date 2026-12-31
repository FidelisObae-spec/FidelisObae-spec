# Hi, I'm Fidelis Obae 👋

**Aspiring NetDevOps Engineer — Python & Ansible network automation**

Based in Nakuru, Kenya. I come from an ICT background in networks, systems and automation, and I'm building practical, testable tools that make network change safer: validate first, plan the change, review it with a human — before anything touches a device.

## What I'm focused on

- Automating network configuration and operations with **Python** and **Ansible**
- Safe, review-first automation: read-only and offline tools first, no surprises
- Learning by building small tools with tests, clean CLIs and honest limitations

## Featured projects

| Project | What it does |
| --- | --- |
| [net-config-drift-auditor](https://github.com/FidelisObae-spec/net-config-drift-auditor) | Read-only Python CLI that compares intended vs observed network configs and reports reviewable drift |
| [safe-change-planner](https://github.com/FidelisObae-spec/safe-change-planner) | Review-only planner that turns config changes into a risk-flagged plan — changes nothing on devices |
| [network-config-ci-validator](https://github.com/FidelisObae-spec/network-config-ci-validator) | Pre-change validator for network topology JSON — catches duplicate IPs, bad VLANs and broken links |
| [net-ipam-lite](https://github.com/FidelisObae-spec/net-ipam-lite) | Small IPv4 IPAM CLI in Python with SQLite-backed pools and reservations |
| [net-slo-monitor](https://github.com/FidelisObae-spec/net-slo-monitor) | Analyzer for synthetic probe data: availability and latency summaries against SLO targets |
| [net-backup-verifier](https://github.com/FidelisObae-spec/net-backup-verifier) | Offline verifier for config backups — SHA-256 manifest checks, freshness policy and SQLite inventory |
| [net-playbook-linter](https://github.com/FidelisObae-spec/net-playbook-linter) | Static linter for Ansible playbooks — task/play hygiene rules in Python + YAML, runs fully offline |
| [net-capacity-forecaster](https://github.com/FidelisObae-spec/net-capacity-forecaster) | Forecasts when interfaces cross a utilisation threshold from counter samples, SQL-backed |
| [net-vlan-auditor](https://github.com/FidelisObae-spec/net-vlan-auditor) | Audits switchport/VLAN inventory against a VLAN policy — access/trunk hygiene findings in SQLite |
| [net-topology-mapper](https://github.com/FidelisObae-spec/net-topology-mapper) | Builds topology graphs from LLDP/CDP neighbour CSVs with an interactive HTML/JavaScript viewer |
| [net-subnet-calculator](https://github.com/FidelisObae-spec/net-subnet-calculator) | IPv4 CIDR calculator in Python — network/broadcast, netmask, usable hosts for any prefix |
| [net-host-discovery](https://github.com/FidelisObae-spec/net-host-discovery) | Lab/authorised-network-only host discovery in Python — ping a private range, save live hosts to CSV, safety guardrails built in |
| [net-config-security-auditor](https://github.com/FidelisObae-spec/net-config-security-auditor) | Read-only offline auditor for device configs — flags Telnet, plain HTTP, default SNMP communities and weak passwords |
| [net-router-log-analyzer](https://github.com/FidelisObae-spec/net-router-log-analyzer) | Offline router log analyser in Python — counts messages by mnemonic and interface, filter by interface or keyword |

## Web & data projects

- [react-netdevops-dashboard](https://github.com/FidelisObae-spec/react-netdevops-dashboard) — React + Vite NetDevOps dashboard over synthetic device data: search, status filters and sorting
- [react-change-ticket-board](https://github.com/FidelisObae-spec/react-change-ticket-board) — React kanban board for network change tickets: add, filter, expand and move tickets between columns
- [js-config-diff-viewer](https://github.com/FidelisObae-spec/js-config-diff-viewer) — offline vanilla-JavaScript diff viewer for device configs: paste old/new, see added and removed lines highlighted
- [slo-uptime-chart-js](https://github.com/FidelisObae-spec/slo-uptime-chart-js) — vanilla-JavaScript SLO/uptime chart from synthetic probe data: availability, latency stats and downtime windows
- [sql-network-inventory](https://github.com/FidelisObae-spec/sql-network-inventory) — SQLite network inventory/IPAM schema with synthetic seed data and reporting queries whose results are checked by tests

## Elsewhere here

- [netdevops-automation-labs](https://github.com/FidelisObae-spec/netdevops-automation-labs) — Ansible playbooks, Python automation scripts and learning notes
- [advanced-customer-analytics](https://github.com/FidelisObae-spec/advanced-customer-analytics) — SQL + Python customer analytics pipeline
- [Fidelis-Obae](https://github.com/FidelisObae-spec/Fidelis-Obae) — portfolio repo and learning journey

## Languages & tooling

**Python and NetDevOps operations first** — automating network operations safely, with Ansible and YAML alongside Python.

Also in my stack: **SQL**, **JavaScript / TypeScript**, **HTML & CSS**, SQLite, Git & GitHub Actions, JSON.
