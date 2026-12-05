# 01 – Initial Alert Triage

## Alert details

| Field | Value |
|---|---|
| Alert ID | `NS-2026-001` |
| Alert title | Multiple Failed Logins Followed by Successful Authentication |
| Initial priority | High |
| Detection time | 2026-11-28 02:17:43 UTC |
| Investigation start | 2026-11-28 02:20:00 UTC |
| Target account | `svc-backup` |
| Destination host | `NS-DC01` |
| Source address | `10.10.20.55` |
| Source workstation | `WKST-044` |

## Initial assessment

The alert is supported by a sequence of failed authentication attempts followed by a successful network logon for the same service account from the same source. The source workstation is not the authorized backup server identified in the supplied asset inventory.

This is suspicious and warrants investigation. It is not yet sufficient to conclude that the activity is malicious.

## Initial timeline

- First supplied failure: 02:14:03 UTC.
- Last supplied failure: 02:16:48 UTC.
- Successful authentication: 02:17:12 UTC.
- Network-share access: 02:18:01 UTC.

Calculated intervals:
- First failure to last failure: 2 minutes 45 seconds.
- Last failure to success: 24 seconds.
- First failure to success: 3 minutes 9 seconds.
- Success to share access: 49 seconds.
- First failure to share access: 3 minutes 58 seconds.

## Priority and disposition

Maintain the alert for investigation. The initial High priority is reasonable because the account is a service account, the source is unexpected based on the supplied inventory, and a successful authentication was followed by share access. Reassess severity as context and impact become clearer.

## Immediate L1 checks

1. Confirm whether the alert is duplicated or already being investigated.
2. Validate the raw 4625 and 4624 records.
3. Check account, source, destination, logon type, authentication package, and Status/SubStatus.
4. Compare the source with the approved asset inventory and expected backup workflow.
5. Correlate the successful logon with subsequent activity using the Logon ID.
6. Escalate if unauthorized activity, privileged actions, or further suspicious behavior is identified.

## Known limitations

The evidence package does not include a confirmed user identity behind the activity, endpoint process lineage, or a complete account privilege inventory. Do not infer that the domain controller was compromised merely because it recorded authentication events.
