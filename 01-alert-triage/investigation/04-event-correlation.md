# 04 – Event Correlation

## Correlation timeline

| Time (UTC) | Event | Source | Interpretation |
|---|---|---|---|
| 02:14:03 | 4625 failure | `WKST-044` → `NS-DC01` | First supplied failed network logon |
| 02:14:18–02:16:33 | 4625 failures | Same source and target | Intermediate events inferred from stated 15-second cadence; individual raw records were not supplied |
| 02:16:48 | 4625 failure | Same source and target | Last supplied failed network logon |
| 02:17:12 | 4624 success | Same source and target | Successful network logon as `svc-backup` |
| 02:18:01 | 5140 share access | Same source and target | Access to `Backup$`; Logon ID matches 4624 |

## Direct correlation

The 4624 event's `TargetLogonId` is `0x7A31F2`. The 5140 event's `SubjectLogonId` is also `0x7A31F2`.

This is a direct session-level correlation when both events are from the same computer and relevant logon context. A Windows Logon ID is local to the computer; it should not be treated as a globally unique identifier across the domain.

## Temporal correlation versus causation

The 4625 failures precede the 4624 success for the same account and source. This is a meaningful sequence and supports the alert logic, but the sequence alone does not prove that the failures caused or enabled the successful authentication.

The 4624-to-5140 relationship is stronger because the Logon ID matches. Even so, the share connection does not prove file-level access or data transfer.

## Correlation gaps

- Complete raw event exports and event record IDs.
- Confirmation that the records share the same host and time synchronization context.
- Endpoint process lineage for `WKST-044`.
- File-level share events (5145/4663), if auditing was enabled.
- Network-flow and backup-application telemetry.
- Historical baseline for this service account.
