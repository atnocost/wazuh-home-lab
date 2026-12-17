# Investigation 04: Sysmon Deployment and Alert Triage

## Objective

Install the built-in Sysmon feature on the Windows 11 Arm64 lab VM (`WIN-DRSS9LSTCCN`), forward its events to Wazuh, and triage the alerts it generates.

## Environment

- Windows 11 Arm64 VM, image version 10.0.26300.10251 (per DISM)
- Wazuh agent `win11-lab` (agent ID 001, 192.168.64.4)
- Wazuh manager `wazuh.manager`
- VM clock: Pacific time (UTC-8). Wazuh dashboard displays EST (UTC-5), 3 hours ahead of the VM.

## Setup

1. Enabled the Windows optional feature: `Dism /Online /Enable-Feature /FeatureName:Sysmon` (no restart requested).
2. Installed Sysmon with `sysmon -i`. Driver (SysmonDrv) and service both started.
3. Confirmed local logging by reading `Microsoft-Windows-Sysmon/Operational` with `Get-WinEvent`. Event ID 1 (process create) and ID 5 (process terminate) were present.
4. Backed up `C:\Program Files (x86)\ossec-agent\ossec.conf` to `ossec.conf.bak`.
5. Added this block before `</ossec_config>` (lines 214-217):

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

6. Restarted the Wazuh service. It came back Running and reconnected to the manager at 192.168.64.1:1514 with no errors in `ossec.log`.

Note: the first attempt to insert the block with a regex replace silently failed (the `Select-String` check returned nothing). Inserting at `LastIndexOf('</ossec_config>')` worked.

## Findings

Query used in Threat Hunting: `data.win.system.providerName:"Microsoft-Windows-Sysmon"` (last 24 hours) returned 27 alerts.

| Rule | Description | Level | Alerts |
|---|---|---|---|
| 92031 | Discovery activity executed | 3 | 18 |
| 92039 | A net.exe account discovery command was initiated | 3 | 8 |
| 92058 | Application Compatibility Database launched | 12 | 1 |

### Rules 92031 and 92039: Wazuh agent startup checks

26 alerts fired in about 1.4 seconds (dashboard 01:05:46-01:05:47, VM 22:05:46-22:05:47), right after the agent restarted at 22:05:44. Sysmon recorded `net.exe accounts`, `net user guest`, `net user administrator`, `reg query` for the logon banner, and about 30 `auditpol.exe /get /subcategory` calls, all running as `NT AUTHORITY\SYSTEM` from SysWOW64. For the `auditpol.exe` events checked, the parent was `C:\Program Files (x86)\ossec-agent\wazuh-agent.exe`. The `ossec.log` shows the agent starting a CIS Windows 11 SCA policy evaluation at the same moment. Conclusion: expected noise from the agent's own SCA scan. The parents of the `net.exe` and `reg.exe` events were not individually checked; they ran in the same second as the confirmed `auditpol.exe` events.

### Rule 92058: sdbinst.exe (level 12, MITRE T1546.011)

- Image: `C:\Windows\System32\sdbinst.exe`, command line `sdbinst.exe -m -bg`
- User: `NT AUTHORITY\SYSTEM`, integrity System
- Parent: `svchost.exe -k LocalSystemNetworkRestricted -p -s PcaSvc` (Program Compatibility Assistant)
- SHA256: `C4B9529CF5E1CC28A3BACD6110083975DA628317F2705C2959EB8DF62699E6CE`
- `Get-AuthenticodeSignature` returned Status Valid, signed by Microsoft Windows (Microsoft Corporation).

There was no `.sdb` file path and no user-launched parent. Verdict: false positive, kept in a watch category and not suppressed, because the same rule firing with an unusual parent or command line would indicate possible shim persistence.

### Test activity with no alerts

At about 22:08:48 VM time I ran `whoami /all`, `hostname`, `ipconfig /all` and `notepad.exe`. Sysmon logged the process creates and terminates (Event IDs 1 and 5), but no Wazuh alert fired and the search for `whoami` returned no results. This shows Sysmon records more than the default Wazuh rules alert on.

## Timeline

| Event | Sysmon UTC | VM (UTC-8) | Dashboard (EST) |
|---|---|---|---|
| Wazuh agent start | 06:05:44 | 22:05:44 | 01:05:44 |
| SCA discovery burst | 06:05:45-06:05:48 | 22:05:45-22:05:48 | 01:05:46-01:05:47 |
| sdbinst.exe alert (92058) | 06:07:31 | 22:07:31 | 01:07:32 |
| Test commands | about 06:08:48 | about 22:08:48 | no alert |

## Evidence







## Takeaways

- Built-in Sysmon with no custom config logs process creation and termination, enough to trace parent-child chains.
- Wazuh's agent generates its own level 3 discovery alerts whenever it starts and runs SCA scans.
- Always compare dashboard, VM and UTC clocks before building a timeline.
