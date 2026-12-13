# Troubleshooting Log

| Problem | Cause | Fix |
|---|---|---|
| First UTM VM malfunctioned | Virtual disk was too full | Deleted the VM and rebuilt it with a 64 GB disk |
| `https://localhost` typed in Terminal returned "no such file" | It is a browser address, not a shell command | Opened it in the browser |
| Browser "connection not private" warning | Self-signed certificate on the local Wazuh dashboard | Proceeded to localhost (local lab only) |
| VM could not reach the Mac at `192.168.1.69` | Wrong address for the VM's Shared Network | Used the gateway address `192.168.64.1` |
| Port 1515 test returned nothing | Mac firewall blocked the Docker ports | Turned the firewall off for the lab (allowing Docker is the cleaner fix) |
| Agent showed Disconnected | Service had not been started | Ran `NET START WazuhSvc` |

## Lessons learned
- Size VM disks generously. A full disk causes failures that do not obviously point to storage.
- Test ports before blaming the application: `Test-NetConnection` from the VM and `nc -vz` from the Mac.
- A VM on Shared Network reaches the host through the gateway address, not the host's Wi-Fi address.
- Match the agent version to the manager version.
