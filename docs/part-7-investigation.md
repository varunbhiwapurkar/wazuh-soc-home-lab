# Part 7 – Security Investigation and Reporting

## Overview

Part 7 is the investigation and reporting stage of the MyDFIR **Build a SOC Lab with Wazuh** series. The focus shifts from building the monitoring platform and generating telemetry to reviewing the activity as a SOC analyst, reconstructing what happened, and communicating the findings.

This document brings together the investigation evidence generated during the earlier lab stages. It does not claim that every possible investigation step was performed as a single end-to-end incident simulation. The findings below are limited to activities and outputs captured or reported during the lab.

## Investigation objectives

- Review endpoint telemetry collected by Wazuh.
- Identify suspicious or security-relevant activity.
- Establish the affected endpoint, account, process, source address, and event timeline where available.
- Correlate related Windows and Linux activity.
- Distinguish observed facts from assumptions.
- Record limitations and recommend follow-up actions.

## Lab architecture and SOC workflow

```mermaid
flowchart TD
    A["SOC lab endpoints"] --> B["Windows 10"]
    A --> C["Ubuntu Linux"]
    B --> D["Windows Security events"]
    B --> E["Sysmon telemetry"]
    C --> F["SSH and journald events"]
    C --> G["System and FIM telemetry"]
    D --> H["Wazuh Windows agent"]
    E --> H
    F --> I["Wazuh Linux agent"]
    G --> I
    H --> J["Wazuh Manager"]
    I --> J
    J --> K["Event decoding and rule evaluation"]
    K --> L["Wazuh Indexer"]
    L --> M["Wazuh Dashboard / Discover"]
    M --> N["SOC analyst triage"]
    N --> O{"Suspicious activity?"}
    O -->|"No"| P["Document or close"]
    O -->|"Yes"| Q["Investigate and correlate"]
    Q --> R["Build timeline and identify entities"]
    R --> S["Assess impact and severity"]
    S --> T["Document findings and recommendations"]
    T --> U["Validate and close"]
    S -.-> V["Active Response path"]
    V -.-> W["Rule-triggered action"]
    W -.-> X["Verify response"]
```

The solid path represents the main collection, monitoring, and investigation workflow. The dashed Active Response path is shown as a conceptual workflow: the lab's final custom rule creation and end-to-end rule-triggered response test remain pending, as documented in [Part 6](part-6-active-response.md).

## Data sources used in the lab

| Endpoint | Data source | Investigation value |
|---|---|---|
| Windows 10 | Windows Security events | Account creation and deletion activity |
| Windows 10 | Sysmon Operational channel | Endpoint process and system telemetry |
| Ubuntu Linux | journald / SSH daemon messages | Successful and failed SSH authentication activity |
| Windows 10 | File Integrity Monitoring exercise | File change monitoring exercise; event validation evidence was not retained |

The Windows agent collected the Sysmon Operational channel. The Linux agent collected journald events. The Wazuh Discover views used during the lab included `wazuh-events-v5*` for normalised events and `wazuh-events-raw-v5*` for raw events.

## Investigation 1 – Windows account management activity

### Observed activity

During the telemetry-generation exercise, a Windows user account was created and later deleted. The corresponding Windows Security event IDs were observed in Wazuh Discover:

- **4720** – A user account was created.
- **4726** – A user account was deleted.

### SOC analyst interpretation

Account creation and deletion can be legitimate administrative activity. They can also be relevant during an investigation if performed unexpectedly, outside an approved change, or in conjunction with other suspicious activity.

### Recommended investigation checks

1. Identify the account affected by each event.
2. Review the event timestamp and initiating account.
3. Check whether the activity matches an approved administrative task.
4. Correlate with nearby logon, privilege, and process events.
5. Record whether the activity is expected or requires escalation.

The lab confirmed the presence of event IDs 4720 and 4726 in Discover. This document does not infer an unauthorised account change from those events alone.

## Investigation 2 – Linux SSH authentication failures

### Observed activity

A controlled SSH test was initiated from the Windows VM to the Ubuntu VM using the non-existent username `fakeuser`.

| Field | Observed value |
|---|---|
| Destination | Ubuntu Linux endpoint |
| SSH process | `sshd` |
| Attempted username | `fakeuser` |
| Source IP | `192.168.216.134` |
| Example source port | `50024` |
| Event messages | Invalid user, authentication failure, failed password, connection reset |

Ubuntu recorded the activity in journald. The Linux Wazuh agent's log-collector state showed journald events being collected with zero reported drops.

After the Wazuh server disk was expanded and Indexer health recovered, five matching events were visible in the `wazuh-events-v5*` Discover view when searching:

```kql
user.name: "fakeuser"
```

The displayed records identified the `sshd` process and source IP `192.168.216.134`.

### SOC analyst interpretation

The activity is a confirmed failed SSH authentication test against the lab Ubuntu endpoint. It demonstrates how repeated invalid-user and failed-password messages can be investigated. Because this was deliberately generated as a lab test, it should not be described as a real external attack.

### Recommended investigation checks

1. Confirm the destination host and SSH service.
2. Identify the attempted username and source IP.
3. Review the event timestamps and number of attempts.
4. Check whether the source is an expected lab endpoint.
5. Look for subsequent successful authentication from the same source.
6. Escalate or apply a controlled response only if the activity is unexpected and the response is authorised.

## Investigation 3 – Successful Linux SSH session

Earlier lab activity also produced a successful SSH session for the legitimate Ubuntu account `varun-ubuntu`. The Wazuh Discover results included successful session information from `systemd-logind`.

This provides useful comparison context for the failed `fakeuser` attempts. A successful session and a failed authentication attempt are different outcomes and should be assessed separately. A successful login is not inherently malicious.

## Investigation 4 – Sysmon and Windows telemetry

Sysmon 15.31 was installed and running on the Windows 10 VM. The Wazuh Windows agent was configured to collect the `Microsoft-Windows-Sysmon/Operational` event channel, and Sysmon events were visible in Wazuh Discover.

Sysmon telemetry can provide supporting endpoint context during investigations, such as process and system activity. The exact event details should be taken from the relevant records rather than inferred from the presence of Sysmon alone.

## Investigation workflow

Use the following repeatable workflow when reviewing a Wazuh event:

1. **Triage** – Identify the alert or event and establish whether it is relevant.
2. **Validate** – Review the original event, endpoint, timestamp, user, process, and source address.
3. **Correlate** – Search for related activity on the same endpoint or involving the same account and source.
4. **Build a timeline** – Arrange the relevant events chronologically.
5. **Assess impact** – Determine which systems and accounts may be affected and what evidence supports that assessment.
6. **Respond** – Follow the approved playbook. Do not perform disruptive actions without authorisation.
7. **Document** – Record evidence, conclusion, limitations, and recommended follow-up.
8. **Close or escalate** – State why the case is closed or what further investigation is required.

## Investigation report template

For future incidents, record:

| Report field | What to capture |
|---|---|
| Case reference | Unique investigation identifier |
| Summary | Brief description of the activity |
| Detection source | Wazuh rule, event, or Discover query |
| Affected assets | Hostname, agent, and operating system |
| Timeline | Timestamped sequence of relevant events |
| Accounts | Usernames and account actions |
| Network indicators | Source/destination IPs and ports |
| Process and event details | Process names, event IDs, and original messages |
| Analysis | What the evidence indicates |
| Impact and severity | Supported assessment of business or technical impact |
| Response | Actions taken, if any |
| Recommendations | Containment, remediation, monitoring, or further checks |
| Limitations | Missing logs, unverified assumptions, or evidence gaps |

## Troubleshooting lesson – Indexer disk pressure

During Part 6 troubleshooting, SSH events were initially not visible in Discover even though Ubuntu recorded them and the Linux agent collected journald events.

The Wazuh Manager log showed Indexer write failures caused by the disk flood-stage watermark and read-only index blocks. The VMware virtual disk was expanded from 20 GB to 40 GB. The Ubuntu partition, LVM physical volume, logical volume, and ext4 root filesystem were extended.

After the change:
- Root filesystem capacity was approximately 38 GB.
- Approximately 20 GB was available.
- Root filesystem usage was approximately 45%.
- Indexer cluster health was green.
- All 125 primary shards were active, with zero unassigned shards.
- The read-only index block settings query returned an empty object.
- A subsequent SSH test produced five matching records in the normalised Wazuh Discover data view.

This was an important operational lesson: an event can be generated and collected at the endpoint but still be unavailable for investigation if downstream indexing is blocked by storage pressure.

## Project limitations and evidence integrity

- The Windows account creation and deletion event IDs were observed in Discover.
- Linux SSH failed-authentication activity was confirmed in Ubuntu journald and later visible in Wazuh Discover.
- Sysmon was installed and its events were visible in Wazuh Discover.
- The FIM exercise was performed on the Windows endpoint, but event-level FIM validation evidence was not retained.
- The Active Response hands-on exercise was reported as completed, but no execution screenshot or log extract was retained.
- The final custom rule creation and end-to-end rule-triggered Active Response test remain pending.

No claim of a successful automated response is made. Findings are limited to the evidence described above.

## Conclusion

The seven-part lab provided hands-on experience deploying Wazuh, connecting Windows and Linux agents, collecting endpoint telemetry, building dashboard visualisations, exploring FIM and rules, practising Active Response, and investigating security-relevant events.

The final investigation stage demonstrates how endpoint evidence can be reviewed and correlated to understand account activity and SSH authentication attempts. It also highlights the importance of validating the full telemetry pipeline, maintaining sufficient Indexer storage, and clearly documenting evidence gaps.

## Safety and scope

All tests described here were performed in an educational lab environment. Investigation and response actions should only be performed on systems and networks that are owned by the operator or explicitly authorised for testing.
