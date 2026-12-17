# Wazuh Home Lab: Windows Log Monitoring and Alert Investigation

## Goal
Build a small SIEM/XDR lab that collects Windows 11 logs in Wazuh, then investigate alerts and document the process the way an analyst would.

## Environment
- Host: MacBook (Apple M2, 16 GB RAM)
- Virtualization: UTM running Windows 11 Arm64 (64 GB disk)
- Wazuh: deployed with Docker (`wazuh-docker`, tag `v4.10.0`, single-node)
- Agent: Wazuh Windows agent v4.10.0 (`win11-lab`, ID 001)

## Four-Week Plan
- **Week 1:** Set up the Windows 11 VM, Docker Desktop and the repo.
- **Week 2:** Deploy Wazuh, install the Windows agent and confirm it shows Active.
- **Week 3:** Generate and investigate alerts, covering triage, timeline and findings.
- **Week 4:** Write up the documentation, add screenshots and polish the repo.

## Investigations
- [Investigation 01: Failed Windows Logons](docs/investigation-01-failed-logons.md): five failed logons (event 4625, rule 60122, level 5) detected from the Windows 11 agent. Verdict: benign true positive from an intentional test.
- [Investigation 02: Failed Logons Followed by a Successful Logon](docs/investigation-02-failures-then-success.md): four failed logons (event 4625, rule 60122, level 5) followed about 13 seconds later by a successful interactive logon (event 4624, rule 60118, level 3) for the same local account. Verdict: benign true positive from an intentional test.
- [Investigation 03: Local Account Creation and Privilege Escalation](docs/investigation-03-account-creation.md): a test local account (`labtest01`) was created (event 4720, rule 60109, level 8), added to the Administrators group (event 4732, rule 60154, level 12), then deleted (event 4726, rule 60111, level 8). Verdict: benign true positive from an intentional test.
- [Investigation 04: Sysmon Deployment and Alert Triage](docs/investigation-04-sysmon.md): Sysmon enabled on the Windows 11 VM and forwarded to Wazuh. Of 27 Sysmon alerts, 26 were level 3 discovery alerts (rules 92031 and 92039) from the Wazuh agent startup checks, and one was a level 12 alert (rule 92058) for `sdbinst.exe`. Verdict: benign; the level 12 alert was a signed Microsoft binary launched by the Program Compatibility Assistant.

## Evidence

**Lab setup and Threat Hunting overview.**

**Wazuh agent active**

![Wazuh agent active](evidence/week1-agent-active.png)

**Failed logons in Wazuh Threat Hunting**

![Failed logons in Wazuh Threat Hunting](evidence/event-log.png)

**Wazuh Threat Hunting view**

![Wazuh Threat Hunting view](evidence/threat-hunting.png)

**Authentication dashboard (9 failures, 71 successes, last 24 hours)**

![Authentication dashboard](evidence/threat-hunting-2.png)

**Investigation 02: failed logons followed by a successful logon.**

Four failed logons (event 4625, rule 60122, level 5):

![Investigation 02 failed logons](evidence/inv02-failures.png)

Successful logon about 13 seconds later (event 4624, rule 60118, level 3):

![Investigation 02 successful logon](evidence/inv02-success.png)

**Investigation 03: local account creation and privilege escalation.**

Account created (event 4720):

![Investigation 03 event 4720](evidence/inv03-4720.png)

Account added to groups (event 4732):

![Investigation 03 event 4732](evidence/inv03-4732.png)

Account deleted (event 4726). The dashboard shows 4 hits because earlier test attempts are included here; they are excluded from the documented timeline:

![Investigation 03 event 4726](evidence/inv03-4726.png)

**Investigation 04: Sysmon alerts in Threat Hunting.**

Sysmon alerts in Threat Hunting: 27 alerts over the last 24 hours (rules 92031, 92039 and 92058).

![Sysmon alerts in Threat Hunting](evidence/sysmon-threat-hunting.png)

Rule 92058 (level 12): `sdbinst.exe` launched by the Program Compatibility Assistant.

![Level 12 sdbinst.exe alert](evidence/sysmon-level-12-threat.png)

Alert details for the same `sdbinst.exe` event (rule 92058).

![Level 12 sdbinst.exe alert detail](evidence/sysmon-level-12-threat-02.png)

## Repo Contents
- [`docs/setup.md`](docs/setup.md): step-by-step build notes
- [`docs/troubleshooting.md`](docs/troubleshooting.md): problems hit and how they were fixed
- [`docs/investigation-template.md`](docs/investigation-template.md): alert investigation write-up
- [`docs/investigation-01-failed-logons.md`](docs/investigation-01-failed-logons.md): completed investigation of failed Windows logons
- [`docs/investigation-02-failures-then-success.md`](docs/investigation-02-failures-then-success.md): completed investigation of failed logons followed by a success
- [`docs/investigation-03-account-creation.md`](docs/investigation-03-account-creation.md): completed investigation of local account creation and privilege escalation
- [`docs/investigation-04-sysmon.md`](docs/investigation-04-sysmon.md): completed investigation of Sysmon deployment and alert triage
- [`evidence/`](evidence/): screenshots supporting the investigations
- [`resources.md`](resources.md): learning platforms and reference sites

## Skills Demonstrated
Log collection, SIEM deployment, endpoint monitoring, alert triage, Windows event log analysis (events 4625, 4624, 4720, 4732 and 4726), MITRE ATT&CK mapping, incident documentation.

## Status
Weeks 1–2 complete: Windows 11 VM running, Wazuh deployed in Docker, agent Active. Week 3 complete: Investigation 01 (failed logons), Investigation 02 (failures followed by a success), Investigation 03 (local account creation and privilege escalation) and Investigation 04 (Sysmon deployment and alert triage) documented. Week 4 complete: write-ups finished and screenshots added to the README.
