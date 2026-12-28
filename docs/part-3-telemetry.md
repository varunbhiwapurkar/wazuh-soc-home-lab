# Part 3 – Generate and Read Telemetry

## Objective

Generate activity on the Windows and Linux endpoints and verify that the resulting security telemetry is collected and searchable in Wazuh Discover.

## Wazuh 5.0 data views

This lab uses Wazuh 5.0.0. The Discover data views used during telemetry review were:

- `wazuh-events-v5*` for normalised events.
- `wazuh-events-raw-v5*` for raw collected events.
- `wazuh-findings-v5*` for findings.

The legacy `wazuh-alerts-*` data view from older Wazuh versions is not the expected event data view in this Wazuh 5.0 lab.

## Linux telemetry

Linux activity was verified in Discover from the Ubuntu endpoint:

- Hostname: `ubuntu-machine`.
- Agent user: `varun-ubuntu`.
- A successful session event was visible with `process.name: systemd-logind`, `event.outcome: success`, and `event.type: start`.
- An SSH invalid-user attempt was also visible. The message included the username `fakeuser` and source address `192.168.216.134`; the process was `sshd`.

Example Discover queries:

```kql
user.name:"fakeuser"
```

```kql
source.ip:"192.168.216.134"
```

```kql
process.name:"sshd"
```

## Windows telemetry

Windows activity was generated and reviewed as part of the tutorial exercise. The user confirmed that Windows account creation and deletion events, including event IDs `4720` and `4726`, were found in Wazuh Discover, along with event details and source IP information.

Example Discover query:

```kql
event.code:"4720" OR event.code:"4726"
```

The Windows agent is named `windows-agent`. Sysmon Operational events were already configured and verified during Part 2.

## Useful Discover searches

Filter to the Windows endpoint:

```kql
wazuh.agent.name:"windows-agent"
```

Filter to the Linux endpoint:

```kql
wazuh.agent.name:"Linux-agent"
```

Search for the Windows account creation and deletion events:

```kql
event.code:"4720" OR event.code:"4726"
```

Search for SSH events from the Linux endpoint:

```kql
process.name:"sshd"
```

Field availability can vary by event source and normalisation. Inspect the event document in Discover to confirm the exact field names before building more specific queries.

## Outcome

Part 3 is complete. Telemetry generated on the Windows and Linux endpoints was reviewed in Wazuh Discover. The lab confirmed visibility of Linux session and SSH activity, and Windows account creation/deletion events with their event IDs and source IP details.

## Evidence still to add

Screenshots and command output can be added after review and sanitisation. Do not commit credentials, tokens, private keys, or other sensitive information.
