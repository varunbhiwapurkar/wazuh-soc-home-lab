# Part 5 – File Integrity Monitoring and Rules

## Objective

Work through the File Integrity Monitoring (FIM) and rules exercises in the MyDFIR Wazuh SOC lab tutorial, using the Wazuh 5.0.0 environment.

## Windows File Integrity Monitoring exercise

The FIM exercise was performed on the Windows endpoint:

- Wazuh agent: `windows-agent`
- Operating system: Windows 10
- Test file: `payroll.txt` on the C: drive
- Actions performed: created the file and edited its contents.

These actions were used as the file-change exercise for Part 5. The user confirmed completing the video. The available notes do not independently establish which specific FIM event types (creation, modification, deletion) were displayed in Discover, so those event types are not claimed here as individually verified.

## Custom SSH detection rule attempt

A custom Sigma rule was drafted in the Wazuh 5.0.0 Ruleset Management interface to identify SSH authentication activity on the Linux agent.

The draft was titled **Linux SSH Authentication Monitoring** and used these detection conditions:

```yaml
detection:
  condition: Selection_1
  Selection_1:
    process.name|all:
      - sshd
    event.category|all:
      - authentication
```

The draft also included:
- Author: `VARUN`
- Level: `medium`
- Status: `experimental`
- Enabled: `true`

### Limitation encountered

The Wazuh 5.0.0 rule-creation workflow required an integration to be selected. The integration creation attempt returned an Internal Server Error. As a result, this custom Sigma rule was **not confirmed saved, tested, promoted, or active**.

The rule draft is retained as a learning attempt only. It must not be described as an operational detection. The rule is also broad: matching SSH authentication events does not, by itself, prove brute-force activity.

## Outcome

The user confirmed completing Part 5 of the tutorial. The Windows FIM exercise used `payroll.txt` on the C: drive, with file creation and editing. The custom Sigma SSH rule was attempted but could not be activated because integration creation failed.

## Evidence

A screenshot of the YAML rule draft was supplied during the work session. It shows the detection definition and its metadata. The screenshot is not embedded in this file because the current GitHub text-file workflow does not support binary image uploads.

No screenshot or event output was supplied that independently verifies the FIM events in Discover. Add sanitised screenshots of the Windows FIM configuration and resulting file-change events when available.

Do not commit passwords, tokens, private keys, or other sensitive information.
