# Wazuh Home Lab: Windows Log Monitoring and Alert Investigation

## Goal
Build a small SIEM/XDR lab that collects Windows 11 logs in Wazuh, then investigate an alert and document the process the way an analyst would.

## Environment
- Host: MacBook (Apple M2, 16 GB RAM)
- Virtualization: UTM running Windows 11 Arm64
- Wazuh: deployed with Docker (`wazuh-docker`, tag `v4.10.0`)
- Agent: Wazuh Windows agent, version matched to the manager

## Four-Week Plan
- **Week 1:** Set up the Windows 11 VM, Docker Desktop and the repo.
- **Week 2:** Deploy Wazuh, install the Windows agent and confirm it shows Active.
- **Week 3:** Generate and investigate an alert, covering triage, timeline and findings.
- **Week 4:** Write up the documentation, add screenshots and polish the repo.

## Repo Contents
- `resources.md`: learning platforms and reference sites
- `docs/`: setup notes, screenshots and investigation write-ups (coming soon)

## Skills Demonstrated
Log collection, SIEM deployment, endpoint monitoring, alert triage, incident documentation.

## Status
Week 1 in progress: Windows 11 VM installed.
