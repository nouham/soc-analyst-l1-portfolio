# 02 – Windows Event Analysis

## Event 4625 – Failed logon

Supplied fields:
- Account: `svc-backup`
- Source IP: `10.10.20.55`
- Workstation: `WKST-044`
- Logon Type: `3`
- Status: `0xC000006D`
- SubStatus: `0xC000006A`

Interpretation:
- `0xC000006D` is a general logon failure status.
- `0xC000006A` indicates an incorrect password.
- Logon Type 3 represents a network logon.

The SubStatus supports the conclusion that the supplied failures involved an incorrect password for the targeted account. It does not identify why the incorrect password was presented. Possible explanations include password guessing, stale credentials, or a misconfigured service/task.

## Event 4624 – Successful logon

Supplied fields:
- Account: `svc-backup`
- Source IP: `10.10.20.55`
- Workstation: `WKST-044`
- Logon Type: `3`
- Authentication package: `NTLM`
- Target Logon ID: `0x7A31F2`

Interpretation:
- The account successfully authenticated over the network.
- NTLM is the recorded authentication package.
- Logon Type 3 does not represent an interactive desktop logon.
- NTLM alone is not proof of malicious activity.

The successful event occurred 24 seconds after the final supplied failure.

## Event 5140 – Network share access

Supplied fields:
- Account: `svc-backup`
- Source IP: `10.10.20.55`
- Share: `\\*\\Backup$`
- Subject Logon ID: `0x7A31F2`

The 5140 Subject Logon ID matches the 4624 Target Logon ID. This directly correlates the share-access event with the successful logon session, assuming the events are from the same computer and relevant audit context.

**Important limitation:** Event 5140 records that a network share was accessed/connected to. It does not prove that files were read, copied, modified, deleted, or exfiltrated. Additional events such as 5145 or 4663, plus endpoint and network telemetry, would be needed to investigate file-level activity.

## Other relevant Windows events

| Event ID | Why collect it | Caution |
|---|---|---|
| 4648 | Explicit credentials were used | Not inherently malicious |
| 4672 | Special privileges assigned to a new logon | Does not prove those privileges were abused |
| 4688 | Process creation | Command-line visibility depends on policy/configuration |
| 4634 | Logoff | Correlate using host and Logon ID |
| 4698 | Scheduled task created | Establish creator and task details |
| 4702 | Scheduled task updated | Establish what changed and by whom |
| 5145 | Detailed network-share access check | Interpret access mask and result carefully |
| 4663 | Object access | Requires appropriate auditing/SACL configuration |

## Further telemetry requested

- Sysmon process creation and network connection events, if deployed.
- Defender endpoint process tree, file, network, and alert evidence.
- PowerShell Operational logs (including 4104 where Script Block Logging is enabled).
- Task Scheduler operational logs and task XML/history.
- Domain controller authentication and account-management events.
- Backup application logs and network-flow records.
