# Investigation 01: Failed Windows Logons

## Summary
Five failed interactive logons were generated on the Windows 11 lab VM and detected by Wazuh. Verdict: **benign true positive** (intentional test of the log pipeline).

## Environment
- Agent: `win11-lab` (agent ID 001, 192.168.64.4), Windows 11 Arm64 in UTM
- Manager: Wazuh `v4.10.0` via `wazuh-docker` on the Mac host

## Detection
- Query (Threat Hunting > Events): `data.win.system.eventID: 4625`
- Result: 5 hits in the last 24 hours
- Rule: 60122 "Logon Failure - Unknown user or bad password", level 5
- Groups: `windows`, `windows_security`, `authentication_failed`
- MITRE (as mapped by Wazuh): T1531 Account Access Removal (Impact)

## Timeline (Dec 13, 2026, EST)
| # | Time | Rule | Level |
|---|---|---|---|
| 1 | 13:44:52.520 | 60122 | 5 |
| 2 | 13:44:54.479 | 60122 | 5 |
| 3 | 13:44:56.552 | 60122 | 5 |
| 4 | 13:44:58.620 | 60122 | 5 |
| 5 | 13:45:01.540 | 60122 | 5 |

The five failures span about 9 seconds, roughly 2 seconds apart. No other 4625 events appeared in the prior 24 hours.

## Key evidence
| Field | Value | Meaning |
|---|---|---|
| Event ID | 4625 (Security) | Account failed to log on |
| Target account | DeVante on WIN-DRSS9LSTCCN | Valid local account |
| Logon type | 2 | Interactive (console) |
| Status / SubStatus | 0xC000006D / 0xC000006A | Valid user,
