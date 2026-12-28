# Part 2 – Connect Agents and Sysmon

## Objective

Connect Linux and Windows endpoints to the Wazuh 5.0.0 server, install Sysmon on the Windows endpoint, and verify that endpoint telemetry is available for monitoring.

## Lab endpoints

| Endpoint | Operating system | Observed IP | Wazuh agent name | Status |
|---|---|---:|---|---|
| Linux endpoint | Ubuntu 24.04.4 | `192.168.216.135` | `Linux-agent` | Active |
| Windows endpoint | Windows 10 Pro | `192.168.216.134` | `windows-agent` | Active |

The addresses are the observed DHCP addresses and may change.

## Linux agent

- Wazuh agent version: 5.0.0.
- Agent service was installed and running.
- The agent was configured to collect journald events and selected local log files.
- Agent log collector state showed journald events being collected with zero reported drops.
- A test message was generated with `logger` and verified locally in the system journal/syslog.
- Agent connectivity was confirmed in the Wazuh Dashboard.

## Windows agent and Sysmon

- Windows Wazuh agent appeared as **Active** in the Wazuh Dashboard.
- Sysmon version: **15.31**.
- Sysmon was downloaded from the official Microsoft Sysinternals download endpoint and extracted.
- Sysmon Modular configuration was obtained from the Olaf Hartong `sysmon-modular` GitHub Releases download.
- Configuration file: `sysmonconfig.xml`.
- Configuration schema version: **4.91**.
- Sysmon reported: `Configuration file validated.`
- Installation command used from an elevated PowerShell session:

```powershell
cd "$env:USERPROFILE\Downloads\Sysmon"
.\Sysmon64.exe -accepteula -i .\sysmonconfig.xml
```

- Sysmon installed the `sysmon64` service and `SysmonDrv` driver.
- The installation output confirmed that the service started successfully.
- Service verification:

```powershell
Get-Service Sysmon64
```

The service status was **Running**.

## Sysmon event collection

The Windows Wazuh agent was configured to collect the Sysmon Operational event channel:

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

Validation performed:

- Sysmon events were confirmed in the Windows Event Viewer / PowerShell event log.
- The user confirmed that Windows Sysmon events were visible in Wazuh Discover.
- The Windows Wazuh agent remained Active in the Dashboard.

## Troubleshooting notes

### Wazuh Indexer ran out of disk space

During this stage, the Wazuh server root filesystem reached 98% usage and the Indexer reported `No space left on device`. The virtual disk was 20 GB, but the root logical volume was only 10 GB. The volume group had 8.22 GB free.

The root logical volume and ext4 filesystem were expanded using the available volume-group space:

```bash
sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
df -hT /
```

After the resize, the root filesystem was approximately 18 GB with 7.7 GB available (55% used at the time of verification).

The Indexer cluster was subsequently confirmed healthy:
- Cluster health: `green`
- Active shards: 132
- Unassigned shards: 0
- No read-only index blocks were reported.

Raw-event indexing was then enabled successfully in the Wazuh Dashboard. A test event generated on the Linux endpoint with `logger` was visible in the `wazuh-events-raw-v5*` data view.

### Windows browser connectivity

The Windows VM browser showed TLS-related errors on several websites. Network connectivity and HTTPS requests were nevertheless verified through PowerShell, including successful HTTP 200 responses from GitHub, YouTube, and Microsoft Learn. Sysmon and its configuration were downloaded using PowerShell, so browser troubleshooting did not block the lab setup.

## Outcome

Part 2 is complete. Both Linux and Windows Wazuh agents are Active, Sysmon 15.31 is installed and running on Windows with the Sysmon Modular configuration, and the user confirmed Sysmon events are visible in Wazuh Discover.

## Evidence still to add

Screenshots and command output can be added after review and sanitisation. No credentials, tokens, private keys, or sensitive endpoint information should be committed.
