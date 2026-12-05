# Incident Report – NS-2026-001

## 1. Incident overview

| Field | Detail |
|---|---|
| Case ID | NS-2026-001 |
| Organization | Northstar Financial Services (synthetic) |
| Alert | Multiple Failed Logins Followed by Successful Authentication |
| Detection time | 2026-11-28 02:17:43 UTC |
| Affected account | `svc-backup` |
| Destination | `NS-DC01` (`10.10.20.10`) |
| Source | `WKST-044` (`10.10.20.55`) |
| Preliminary severity | Medium |
| Status | Open / escalated to L2 |
| Assessment | Suspicious; cause undetermined |

## 2. Executive summary

On 28 November 2026, a sequence of twelve failed network logon attempts targeting the `svc-backup` account was followed by a successful network authentication from `WKST-044`, a finance workstation not identified as the authorized backup server in the supplied asset inventory. A subsequent Event 5140 recorded access to the `Backup$` network share. The successful logon and share-access events contain matching Logon IDs, correlating them to the same logon session.

The account password had reportedly been changed three days earlier, and a scheduled task running under the service account was present on the source workstation. However, the task's 15-minute schedule does not directly explain the 15-second failure cadence. The available evidence does not establish malicious intent, file-level access, data exfiltration, or compromise of the domain controller. The activity remains suspicious and requires L2 investigation.

## 3. Affected assets

| Asset | Role | Relevance |
|---|---|---|
| `NS-DC01` | Domain controller | Recorded authentication and share-access events |
| `WKST-044` | Finance workstation | Source of authentication attempts |
| `NS-BACKUP01` | Authorized backup server | Baseline asset identified in inventory |
| `svc-backup` | Service account | Target of failed and successful authentication |

## 4. Timeline

| Time (UTC) | Activity |
|---|---|
| 02:14:03 | First supplied Event 4625 |
| 02:14:18–02:16:33 | Intermediate failures inferred from the stated 15-second cadence |
| 02:16:48 | Last supplied Event 4625 |
| 02:17:12 | Event 4624 successful network logon |
| 02:18:01 | Event 5140 network-share access |

The intermediate timestamps are inferred from the supplied cadence; they are not presented as individually reviewed raw records.

## 5. Technical findings

### Authentication failures

Twelve Event 4625 failures targeted `svc-backup` from `10.10.20.55` (`WKST-044`). Logon Type was 3. Status `0xC000006D` with SubStatus `0xC000006A` indicates a general logon failure with an incorrect-password substatus.

### Successful authentication

Event 4624 recorded a successful Logon Type 3 authentication using NTLM from the same source. The Target Logon ID was `0x7A31F2`.

### Network-share access

Event 5140 recorded access to `\\*\\Backup$` by `svc-backup`. Its Subject Logon ID was `0x7A31F2`, matching the 4624 event.

This supports a same-session correlation. It does not prove that files were read, copied, modified, deleted, or exfiltrated.

### Contextual evidence

- The authorized backup server in the supplied inventory is `NS-BACKUP01` (`10.10.20.40`).
- The source was `WKST-044` (`10.10.20.55`).
- The service-account password reportedly changed three days before the event.
- Backup configuration reportedly changed on the same day.
- A `BackupStatusCheck` scheduled task was present on `WKST-044`, configured to run every 15 minutes under `svc-backup`.
- Its last recorded execution was 02:14 UTC.
- Task creator, modification history, XML, action, and process lineage were not supplied.

## 6. MITRE ATT&CK

- **T1110 – Brute Force:** possible hypothesis based on repeated failures; not confirmed.
- **T1078 – Valid Accounts:** valid account authentication occurred, but adversarial use is not established.
- **T1053.005 – Scheduled Task:** a task exists, but there is no evidence it was created or abused by an adversary.

See [MITRE mapping](../investigation/06-mitre-mapping.md) for limitations.

## 7. Impact assessment

**Confirmed:** repeated failed authentication, a subsequent successful network logon, and a network-share access event associated with the same logon session.

**Not established:** file-level access, data modification, exfiltration, lateral movement, persistence, credential theft, or domain-controller compromise.

The absence of supplied evidence for these activities is not proof that they did not occur. Additional telemetry is required.

## 8. Severity and confidence

Preliminary severity is **Medium**, subject to the organization's severity matrix. Confidence is high in the supplied authentication sequence and 4624-to-5140 session correlation, but low regarding the cause and intent.

## 9. Actions and recommendations

### L1 actions

- Preserve the supplied event details and timeline.
- Record the source/destination, account, Logon Type, Status/SubStatus, authentication package, and matching Logon ID.
- Compare source and account behavior against approved inventory and known backup procedures.
- Escalate with explicit evidence gaps and hypotheses.

### L2 investigation

1. Obtain scheduled task XML, history, creator, and modification events (including 4698/4702 where available).
2. Review process creation telemetry (4688/Sysmon/EDR) around 02:14–02:18 UTC.
3. Review Defender device timeline, process tree, file events, and network connections.
4. Check file-level share auditing (5145/4663) if enabled.
5. Review backup application logs and network-flow data.
6. Validate the password and backup-configuration changes against approved change records.
7. Compare historical `svc-backup` authentication patterns and identify other source hosts.
8. Confirm the service account's actual privileges and dependencies before any containment action.

### Containment considerations

If unauthorized activity is substantiated or active risk is identified, L2/IR should consider targeted containment under the approved runbook. Account disablement, password rotation, host isolation, and service changes should be coordinated with the service owner to avoid disrupting backups and to preserve evidence.

## 10. Final disposition

**Open – escalated to L2.** The activity is suspicious, but the available evidence is insufficient to confirm malicious activity or classify it as benign. Further endpoint, identity, task, and file-access telemetry is required.

---

**Data note:** This report uses fictional training data. No real organization or customer environment is represented.
