# Investigation 03: Local Account Creation and Privilege Escalation

## Objective
Detect creation of a local account, its addition to the Administrators group, and its deletion, using Windows Security events collected by Wazuh.

## Environment
- Wazuh v4.10.0 (wazuh-docker, single-node) on macOS (M2)
- Agent: win11-lab (ID 001), Windows 11 Arm64 in UTM
- Test account: labtest01 (deleted after the test)

## Actions performed
Commands were run from an elevated PowerShell session. The password was entered at the prompt and is not recorded here.

1. `net user labtest01 * /add`
2. `net localgroup administrators labtest01 /add`
3. `net user labtest01 /delete`

## Windows event log evidence (VM clock, 2026-12-16)
| Time | Event ID | Description |
|---|---|---|
| 9:22:27 PM | 4720 | User account created |
| 9:22:27 PM | 4732 | Member added to Users group |
| 9:22:43 PM | 4732 | Member added to Administrators group |
| 9:22:52 PM | 4726 | User account deleted |

## Wazuh detections (dashboard time, 2026-12-17, EST)
| Time | Event ID | Rule ID | Description | Level |
|---|---|---|---|---|
| 00:22:28 | 4720 | 60109 | User account enabled or created | 8 |
| 00:22:28 | 4732 | 60170 | Users Group Changed | 5 |
| 00:22:44 | 4732 | 60154 | Administrators Group Changed | 12 |
| 00:22:53 | 4726 | 60111 | User account disabled or deleted | 8 |

Dashboard times are 3 hours ahead of the VM clock.

## Evidence
![4720 account created](../evidence/inv03-4720.png)
![4732 group changes](../evidence/inv03-4732.png)
Account deleted (event 4726). The dashboard shows 4 hits because earlier test attempts are included here; they are excluded from the documented timeline.

![4726 account deleted](../evidence/inv03-4726.png)

## Analysis
Wazuh alerted on every stage of the account lifecycle within about one second of each Windows event. The highest-severity alert (level 12, rule 60154) fired on the Administrators group change, the privilege-escalation step. Account creation and deletion were level 8. The automatic Users group add was level 5.

This pattern maps to MITRE ATT&CK T1136.001 (Create Account: Local Account) and T1098 (Account Manipulation). Deleting the account afterward is typical cleanup behavior.

Earlier attempts the same night (00:17, 00:18, and 00:19 EST) produced the same alerts and are not part of this timeline.

## Conclusion
Default Wazuh rules detected account creation, Administrators group membership change, and account deletion with no custom configuration. No detection gaps were found for this scenario.

## Cleanup
`net user` confirmed that labtest01 no longer exists.
