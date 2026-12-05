# 03 – Threat Hypotheses

The purpose of this analysis is to compare plausible explanations, not to force a premature verdict.

| Hypothesis | Supporting evidence | Contradicting / missing evidence | Assessment |
|---|---|---|---|
| Password guessing / brute force | Twelve failures against one account, followed by success; repeated 15-second cadence | No evidence of attacker tooling, broader targeting, or malicious intent | Plausible; unconfirmed |
| Password spraying | Repeated authentication failures can occur in password attacks | Supplied evidence shows one account, not one password tested across many accounts | Not established |
| Credential stuffing | A successful login after failures can be consistent with use of exposed credentials | No evidence of credential reuse or breach-derived credential lists | Not established |
| Stale credentials / misconfiguration | Account password reportedly changed three days earlier; backup configuration reportedly updated the same day; scheduled task runs as `svc-backup` | The task runs every 15 minutes, while failures occurred every 15 seconds; task execution details and configuration history are missing | Plausible; needs validation |
| Legitimate automation | `BackupStatusCheck` task exists and runs under the service account | Its cadence does not explain the observed 15-second failures without additional process/retry evidence; source workstation is not the authorized backup server | Possible but not verified |
| Unauthorized use of service account | Authentication originated from a workstation not identified as the authorized backup server; employee/owner context is unknown | No direct evidence identifying an unauthorized actor or malicious actions | Suspicious; requires L2 investigation |

## Most useful next evidence

1. Task XML, task history, creator, modification time, and change ticket.
2. Process creation telemetry around 02:14–02:18 UTC, including parent process, command line, image path, hash, and signature.
3. Account password-change records and backup configuration change records.
4. Historical authentication baseline for `svc-backup`.
5. File-level share auditing and backup application logs.
6. Network connections from `WKST-044` during and after the authentication sequence.

## Working conclusion

The supplied evidence supports suspicious authentication activity with a plausible stale-credential or automation explanation. The mismatch between the scheduled task's 15-minute cadence and the observed 15-second failures remains unresolved. No hypothesis is confirmed.
