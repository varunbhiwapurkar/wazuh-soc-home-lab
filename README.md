# Wazuh SOC Home Lab

A hands-on Security Operations Center (SOC) home lab built with Wazuh. This project documents the deployment, configuration, testing, and investigation work completed while building a small virtual SOC environment.

The lab is being developed incrementally. Each stage records the environment, commands and configuration changes, validation evidence, troubleshooting notes, and lessons learned.

## Objectives

- Deploy and operate a Wazuh security monitoring platform.
- Connect endpoint agents and collect host telemetry.
- Generate and investigate security events.
- Explore dashboards, detection rules, and file integrity monitoring.
- Practice alert triage, threat investigation, and incident response.
- Maintain reproducible technical documentation and sanitised evidence.

## Lab environment

| Component | Current configuration |
|---|---|
| Hypervisor | VMware Workstation |
| Wazuh server OS | Ubuntu Server 24.04.4 LTS |
| Wazuh version | 5.0.0 |
| Wazuh components | Manager, Indexer, Dashboard |
| VM memory | 8 GB |
| VM CPU | 2 vCPUs |
| VM disk | 40 GB (expanded from 20 GB; Ubuntu root filesystem approximately 38 GB) |
| Network interface | `ens33` |
| IPv4 assignment | DHCP |
| Initial observed IPv4 address | `192.168.216.132` (may change because DHCP is enabled) |

## Project progress

| Stage | Focus | Status |
|---|---|---|
| 1 | Deploy the Wazuh server | Complete |
| 2 | Connect agents and Sysmon | Complete |
| 3 | Generate and read telemetry | Complete |
| 4 | Build the SOC dashboard | Complete |
| 5 | File Integrity Monitoring and rules | Complete |
| 6 | Active response | Partially complete – hands-on exercise completed; final custom rule and end-to-end response test pending |
| 7 | Security investigation | Not started |

## Documentation

- [Part 1 – Deploy the Wazuh server](docs/part-1-deployment.md)
- [Part 2 – Connect agents and Sysmon](docs/part-2-agents.md)
- [Part 3 – Generate and read telemetry](docs/part-3-telemetry.md)
- [Part 4 – Build the SOC dashboard](docs/part-4-dashboard.md)
- [Part 5 – File Integrity Monitoring and rules](docs/part-5-fim-and-rules.md)\n- [Part 6 – Active response](docs/part-6-active-response.md)

## Version notes

This lab uses Wazuh 5.0.0. Some tutorials and online guides use older Wazuh releases and may refer to different paths, services, or configuration files. Commands and paths in this repository will be based on the installed environment and verified before use.

The manager configuration file identified on this installation is:

```text
/etc/wazuh-manager/wazuh-manager.conf
```

The manager installation directory observed on this installation is:

```text
/var/wazuh-manager
```

Do not assume that paths from older releases map directly to this layout.

## Evidence

Screenshots and command output will be added after being reviewed and sanitised. No passwords, private keys, tokens, or other credentials should be committed.

## Learning reference

This lab follows the seven-part **Build a SOC Lab with Wazuh** tutorial series by MyDFIR, with version-specific adjustments documented where necessary. The implementation and validation notes in this repository describe this lab environment.

## Disclaimer

This is an educational home lab. Test detection and response actions only on systems and networks that you own or are explicitly authorised to use.
