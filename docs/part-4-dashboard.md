# Part 4 – Build the SOC Dashboard

## Objective

Create visualisations in the Wazuh Dashboard to make endpoint telemetry easier to review and investigate.

## Environment and data view

- Wazuh version: 5.0.0.
- Data view shown in the visualisation editor: `wazuh-findings-v5*`.
- Visualisations were configured using the DQL query bar and field aggregations.

## Visualisations created

### Event-code line visualisation

A line chart was configured to show event counts over time, split by `event.code`.

The query used in the editor was:

```kql
event.code: ("13" OR "12" OR "7045" OR "1" OR "AVC")
```

The chart displayed separate series for the event-code values returned by the selected data view. The screenshot captured an Indexer `Too Many Requests` error while saving the `event.code` aggregation. This is recorded as a save-time issue in the captured evidence, not as confirmation that this particular chart was saved successfully.

### Password-related activity table

A data table was configured with the query:

```kql
"password"
```

and filtered to the Linux agent:

```kql
wazuh.agent.name: Linux-agent
```

The table included agent name, timestamp, source user ID, source IP, and count. Four matching records were displayed, with source IP `192.168.216.134`.

### Linux SSH authentication activity table

A more focused SSH table was then configured using:

```kql
process.name:"sshd"
```

with the filter:

```kql
wazuh.agent.name: Linux-agent
```

The table displayed these fields:

- `wazuh.agent.name`
- `@timestamp`
- `source.ip`
- `event.outcome`
- `user.name`
- `source.port`
- `process.name`

The observed results included failed SSH activity for `fakeuser` and successful SSH activity for `varun-ubuntu`. The source IP shown was `192.168.216.134`, and the process was `sshd`.

## Investigation notes

- The failed entries for `fakeuser` represent invalid-user SSH activity observed in the Linux telemetry.
- The successful entries for `varun-ubuntu` represent successful SSH/session activity.
- The table is a useful starting point for comparing successful and failed authentication activity by username and source IP.
- A matching search for the word `password` should not automatically be interpreted as a failed authentication; inspect the event message and outcome before classifying it.

## Outcome

Part 4 is marked complete based on the user's confirmation that the tutorial was completed and the visualisation configurations shown in the supplied screenshots. The screenshots demonstrate an event-code line chart configuration, a password-related activity table, and a Linux SSH authentication table.

## Evidence

Screenshots were supplied during the work session. The repository documentation records the evidence and its meaning. Image files should be committed under `docs/images/` and embedded here once binary image upload is available; the screenshots themselves are not embedded in this commit.

