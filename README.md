# Wazuh Home Lab: Windows Log Monitoring and Alert Investigation

A self-built SIEM/XDR lab. A Windows 11 VM sends its logs to a Wazuh server running in Docker. I generated test activity on the VM, triaged the alerts it produced, and wrote each one up as an analyst would: what fired, what the evidence shows, and the verdict.

**Result:** four investigations covering failed logons, a failed-then-successful logon, local account creation with privilege escalation, and Sysmon process monitoring. All four were benign.

## Goal
Build a small SIEM/XDR lab that collects Windows 11 logs in Wazuh, then investigate alerts and document the process the way an analyst would.

## Environment
- Host: MacBook (Apple M2, 16 GB RAM)
- Virtualization: UTM running Windows 11 Arm64 (64 GB disk)
- Wazuh: deployed with Docker (`wazuh-docker`, tag `v4.10.0`, single-node)
- Agent: Wazuh Windows agent v4.10.0 (`win11-lab`, ID 001)

## Project Plan
- **Week 1:** Set up the Windows 11 VM, Docker Desktop and the repo.
- **Week 2:** Deploy Wazuh, install the Windows agent and confirm it shows Active.
- **Week 3:** Generate and investigate alerts, covering triage, timeline and findings.
- **Week 4:** Write up the documentation, add screenshots and polish the repo.

## Investigations

| # | Scenario | Key events and rules | Verdict |
|---|----------|----------------------|---------|
| [01](docs/investigation-01-failed-logons.md) | Failed Windows logons | Five failed logons: event 4625, rule 60122, level 5 | Benign true positive (intentional test) |
| [02](docs/investigation-02-failures-then-success.md) | Failed logons followed by a successful logon | Four failures (event 4625, rule 60122, level 5), then a successful interactive logon about 13 seconds later (event 4624, rule 60118, level 3) for the same local account | Benign true positive (intentional test) |
| [03](docs/investigation-03-account-creation.md) | Local account creation and privilege escalation | Test account `labtest01` created (event 4720, rule 60109, level 8), added to Administrators (event 4732, rule 60154, level 12), then deleted (event 4726, rule 60111, level 8) | Benign true positive (intentional test) |
| [04](docs/investigation-04-sysmon.md) | Sysmon deployment and alert triage | 27 Sysmon alerts: 26 at level 3 (rules 92031 and 92039, discovery checks from the Wazuh agent startup) and 1 at level 12 (rule 92058, `sdbinst.exe`) | Benign: `sdbinst.exe` was a signed Microsoft binary launched by the Program Compatibility Assistant |

## Key Evidence
Each investigation document includes its own screenshots. The four below show the lab working and the two highest-severity alerts.

**Wazuh agent active**

![Wazuh agent active](evidence/week1-agent-active.png)

**Authentication dashboard (9 failures, 71 successes, last 24 hours)**

![Authentication dashboard](evidence/threat-hunting-2.png)

**Investigation 03: test account added to the Administrators group (event 4732, level 12)**

![Investigation 03 event 4732](evidence/inv03-4732.png)

**Investigation 04: `sdbinst.exe` launched by the Program Compatibility Assistant (rule 92058, level 12)**

![Level 12 sdbinst.exe alert](evidence/sysmon-level-12-threat.png)

## Repo Contents
- [`docs/setup.md`](docs/setup.md): step-by-step build notes
- [`docs/troubleshooting.md`](docs/troubleshooting.md): problems hit and how they were fixed
- [`docs/investigation-template.md`](docs/investigation-template.md): alert investigation write-up template
- [`docs/investigation-01-failed-logons.md`](docs/investigation-01-failed-logons.md): completed investigation of failed Windows logons
- [`docs/investigation-02-failures-then-success.md`](docs/investigation-02-failures-then-success.md): completed investigation of failed logons followed by a success
- [`docs/investigation-03-account-creation.md`](docs/investigation-03-account-creation.md): completed investigation of local account creation and privilege escalation
- [`docs/investigation-04-sysmon.md`](docs/investigation-04-sysmon.md): completed investigation of Sysmon deployment and alert triage
- [`evidence/`](evidence/): all screenshots supporting the investigations
- [`resources.md`](resources.md): learning platforms and reference sites

## Skills Demonstrated
Log collection, SIEM deployment, endpoint monitoring, alert triage, Windows event log analysis (events 4625, 4624, 4720, 4732 and 4726), Sysmon deployment and event triage, MITRE ATT&CK mapping, incident documentation.

## Status
All four planned phases complete, December 13–17, 2026. Weeks 1–2: Windows 11 VM running, Wazuh deployed in Docker, agent Active. Week 3: Investigations 01 to 04 documented. Week 4: write-ups finished and screenshots added.
