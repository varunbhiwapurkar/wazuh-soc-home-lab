# Part 6 – Active Response

## Overview

This stage follows Part 6 of the MyDFIR **Build a SOC Lab with Wazuh** tutorial series and covers Wazuh Active Response.

The tutorial walkthrough and hands-on Active Response exercise were completed in the lab. However, the final rule-creation step could not be completed, so an end-to-end rule-triggered Active Response test is not claimed.

## Lab context

- Wazuh version: 5.0.0
- Wazuh server OS: Ubuntu Server 24.04.4 LTS
- Hypervisor: VMware Workstation
- Connected endpoints: Windows 10 agent and Ubuntu 24.04.4 agent

## Active Response work

The Active Response portion of the tutorial was carried out in the lab. No screenshots or execution-log extracts were retained for this stage, so the specific response action and its execution are recorded as user-reported activity rather than independently evidenced results.

The final tutorial step, which involved creating the rule needed to trigger the response, was not completed. Therefore, this document does not claim that a custom rule successfully triggered an automated response or that a full detection-to-response workflow was validated.

## Wazuh 5.0.0 configuration difference

The tutorial referred to the older manager configuration path:

`/var/ossec/etc/ossec.conf`

That file did not exist on this Wazuh 5.0.0 manager installation. The manager configuration file identified on the server was:

`/etc/wazuh-manager/wazuh-manager.conf`

Its contents and structure differed from the configuration shown in the tutorial. The older tutorial configuration was not copied blindly into the Wazuh 5.0.0 manager configuration.

The Ubuntu Linux agent still uses its own agent configuration at:

`/var/ossec/etc/ossec.conf`

Manager and agent paths must not be treated as interchangeable.

## Troubleshooting: Indexer disk watermark

During the Part 6 work, SSH authentication failures generated from the Windows VM were initially not visible in Wazuh Discover.

Investigation confirmed that Ubuntu was recording the SSH failures in journald and the Linux Wazuh agent's log collector was collecting journald events with zero reported drops. The Wazuh server logs showed Indexer write failures caused by the disk flood-stage watermark and read-only index blocks.

The VMware virtual disk was expanded to 40 GB. Ubuntu's partition and LVM physical volume were extended, and the root logical volume and ext4 filesystem were resized.

After expansion:
- Root filesystem: approximately 38 GB
- Available root filesystem space: approximately 20 GB
- Root filesystem usage: approximately 45%
- Indexer cluster health: green
- Active shards: 125
- Unassigned shards: 0
- Read-only index block settings query: returned an empty object

A subsequent SSH test confirmed that five events for `user.name: "fakeuser"` appeared in the `wazuh-events-v5*` data view. The events showed process `sshd` and source IP `192.168.216.134`.

This troubleshooting confirmed that the earlier event-visibility issue coincided with Indexer disk pressure. It is separate from the unfinished custom rule step.

## Completion status

| Activity | Status |
|---|---|
| Part 6 tutorial walkthrough | Completed |
| Active Response hands-on exercise | Completed (user-reported; no retained screenshot or log evidence) |
| Wazuh 5.0.0 configuration-path difference identified | Completed |
| Final custom rule creation | Not completed |
| Rule-triggered Active Response test | Not completed |
| End-to-end detection and response validation | Pending |

## Evidence and limitations

No screenshots or Active Response execution-log extracts were retained for this stage. The documentation therefore distinguishes user-reported hands-on work from results that were subsequently verified in the dashboard or terminal.

The SSH event visibility and Indexer recovery details above are supported by the terminal output and Wazuh Discover results captured during troubleshooting. They do not prove that an Active Response rule was successfully created or triggered.

## Next steps

- Identify the Wazuh 5.0.0-supported workflow for creating and managing the required custom detection rule.
- Confirm the appropriate Active Response configuration and response script locations for this installed version before making changes.
- Create a suitable lab-only rule and test it against a controlled event.
- Verify the response execution using the relevant agent logs and manager records.
- Add sanitised screenshots or log extracts if the exercise is repeated.

## Safety note

Active Response can interrupt connectivity or change endpoint state. Test only in this isolated lab, use a reversible response, and avoid actions that could block the administrator's management access.
