# Investigation 02: Failed Logons Followed by a Successful Logon

**Date:** Dec 14, 2026 (EST)
**Analyst:** DeVante
**Environment:** Wazuh v4.10.0 manager, agent `win11-lab` (ID 001), Windows 11 Arm64 VM
**Classification:** Benign true positive (intentional test)

## Objective
Generate a sequence of failed interactive logons followed by a successful
logon, then confirm Wazuh recorded both and find the successful event among
the background logon noise.

## Test performed
Several wrong passwords were entered at the Windows 11 VM console, followed
by the correct password. I recorded four failures in Wazuh.

## Timeline (Wazuh timestamps, EST)

| Time | Rule | Description | Level |
|---|---|---|---|
| 00:28:52.822 | 60122 | Logon Failure - Unknown user or bad password | 5 |
| 00:28:59.156 | 60122 | Logon Failure - Unknown user or bad password | 5 |
| 00:29:06.163 | 60122 | Logon Failure - Unknown user or bad password | 5 |
| 00:29:09.829 | 60122 | Logon Failure - Unknown user or bad password | 5 |
| 00:29:23.129 | 60118 | Windows Workstation Logon Success | 3 |

The failures span about 17 seconds. The success follows the last failure by
about 13.3 seconds. The event system times agree: 05:29:08.808 UTC for the
last failure and 05:29:22.106 UTC for the success.

## Key evidence: last failed logon (Event 4625)

| Field | Value |
|---|---|
| Event ID | 4625 |
| Rule | 60122, level 5 |
| Logon type | 2 (interactive) |
| Target account | WIN-DRSS9LSTCCN\DeVante |
| Source address | 127.0.0.1 |
| Status / SubStatus | 0xC000006D / 0xC000006A (bad password for a valid user) |
| Logon process | User32 |
| Event record ID | 20360 |
| System time (UTC)

## Screenshots

Four failed logons (event 4625, rule 60122, level 5):

![Four failed logons](../evidence/inv02-failures.png)

Successful logon about 13 seconds later (event 4624, rule 60118, level 3):

![Successful logon](../evidence/inv02-success.png)
