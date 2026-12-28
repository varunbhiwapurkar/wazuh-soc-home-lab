# Part 1 – Deploy the Wazuh Server

**Status:** Complete  
**Platform:** VMware Workstation  
**Wazuh version:** 5.0.0

## Goal

Deploy the Wazuh server components on an Ubuntu Server virtual machine and verify that the Wazuh web dashboard is accessible.

## Environment

| Item | Recorded value |
|---|---|
| Hypervisor | VMware Workstation |
| Virtual machine name | `Wazuh-server` |
| Operating system | Ubuntu Server 24.04.4 LTS |
| Memory | 8 GB |
| CPU | 2 vCPUs |
| Virtual disk | 20 GB |
| Network interface | `ens33` |
| IPv4 configuration | DHCP |
| Observed IPv4 address | `192.168.216.132` |
| Wazuh version | 5.0.0 |

The IP address above was visible in the server login screen at the time of capture. Because DHCP is enabled, it is not guaranteed to remain the same.

## Components installed

The following Wazuh components were confirmed as installed:

- Wazuh Manager
- Wazuh Indexer
- Wazuh Dashboard

The `wazuh-manager` systemd service was previously checked and reported as active/running.

## Verification performed

### 1. Ubuntu Server

The VM booted successfully and allowed the `varun` user to log in. The login banner identified the operating system as Ubuntu 24.04.4 LTS.

### 2. Network configuration

The Netplan configuration was inspected with:

```bash
sudo cat /etc/netplan/*.yaml
```

The relevant configuration was:

```yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: true
```

This confirms that IPv4 addressing is configured through DHCP.

### 3. Wazuh installation layout

The installed manager layout differs from paths commonly shown in older Wazuh tutorials.

Observed manager installation directory:

```text
/var/wazuh-manager
```

Observed manager configuration file:

```text
/etc/wazuh-manager/wazuh-manager.conf
```

The older `/var/ossec` path was not present on this installation. The older configuration path should not be assumed to exist. Use the configuration paths verified on the installed version.

### 4. Dashboard access

The Wazuh Dashboard was opened successfully in a browser. The Overview page loaded and displayed the initial state:

- No agents registered.
- Zero findings across the displayed severity categories.
- No MITRE ATT&CK tactics observed.
- No monitored files reported by File Integrity Monitoring.

This is the initial baseline before endpoint agents are enrolled and telemetry is generated. These zero values do not demonstrate that detection has been fully tested; those activities belong to later stages.

## Version-specific notes and deviations

The tutorial series may show file paths and configuration steps from a different Wazuh release. During this deployment, the expected older `ossec.conf` and Filebeat configuration files could not be located.

The installed environment instead exposes the manager configuration at:

```text
/etc/wazuh-manager/wazuh-manager.conf
```

No replacement configuration was created solely to imitate the older tutorial. Any further configuration changes will be based on the actual Wazuh 5.0.0 installation and verified before being documented.

## Evidence collected

The following evidence has been captured during this stage:

1. Ubuntu Server login screen showing Ubuntu 24.04.4 LTS and the VM network address.
2. Wazuh Dashboard Overview showing successful browser access and the initial no-agent state.
3. Netplan YAML output showing `dhcp4: true`.

Screenshots are not yet stored in this repository. They will be added after review and sanitisation.

## Outcome

The Ubuntu Server VM is running under VMware Workstation, the Wazuh 5.0.0 Manager, Indexer, and Dashboard are installed, and the dashboard is accessible. The server deployment stage is complete.

## Next stage

**Part 2 – Connect Agents and Sysmon**

The next stage will focus on connecting endpoint agents and beginning endpoint telemetry collection. The server's DHCP address should be checked before configuring agent connectivity, as it may change.
