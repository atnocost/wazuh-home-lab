# Setup Notes

## 1. Windows 11 VM (UTM)
- Created a Windows 11 Arm64 VM with "Install Windows 10 or higher" and "Install drivers and SPICE tools".
- 64 GB virtual disk, no shared directory.
- Installed UTM Guest Tools after the first boot.
- Network mode: Shared Network.

## 2. Wazuh on the Mac (Docker)
- Installed Docker Desktop.
- Cloned `wazuh-docker` at tag `v4.10.0` and used the `single-node` deployment.
- Started the stack with Docker Compose. Three containers came up: manager, indexer and dashboard.
- Dashboard: `https://localhost`. The browser warns about a self-signed certificate, which is expected for a local lab.
- Change the default dashboard credentials if you ever expose this beyond your own machine.

## 3. Windows agent
- Dashboard: Agents > Deploy new agent > Windows (MSI 32/64 bits, which runs on Arm64 through emulation).
- Server address: `192.168.64.1` (the Mac as seen from the VM).
- Agent name: `win11-lab`, group: `default`.
- Ran the generated command in an admin PowerShell, then `NET START WazuhSvc`.

## 4. Verification
- Port tests from the VM: `(Test-NetConnection 192.168.64.1 -Port 1515).TcpTestSucceeded` returned `True` (also for 1514).
- Agent log showed it connected to `192.168.64.1:1514/tcp` and came online.
- Dashboard shows `win11-lab` (ID 001) as Active, version 4.10.0.
