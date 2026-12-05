# 05 – Verdict and Severity Assessment

## Preliminary verdict

**Suspicious activity – cause undetermined; escalated to L2.**

The available evidence confirms repeated failed network authentication attempts for `svc-backup`, followed by a successful network logon from `WKST-044`, then a network-share access event associated with the same logon session. The source is not the authorized backup server listed in the supplied inventory.

A password change three days earlier and a scheduled task running under the service account provide a plausible stale-credential or automation explanation. However, the observed 15-second failure cadence is not explained by the task's 15-minute schedule. The task's ownership and execution details are unknown.

The evidence does not establish malicious access, file modification, data theft, or domain-controller compromise. The activity cannot currently be classified as benign.

## Preliminary severity: Medium

This is a training assessment, not a universal severity label. The final rating must follow the organization's severity matrix.

Rationale:
- Successful authentication followed repeated failures.
- Source workstation is unexpected based on the supplied inventory.
- A service account was involved.
- A network share was subsequently accessed.
- No confirmed destructive activity, file-level access, lateral movement, or exfiltration is supplied.

## Confidence

| Dimension | Confidence | Reason |
|---|---|---|
| Authentication sequence occurred | High | Explicit synthetic event records and timestamps |
| 4624 and 5140 share the same logon session | High, subject to same-host context | Matching Logon ID |
| Activity was unauthorized | Moderate | Source is unexpected and automation explanation unresolved |
| Malicious intent | Low / undetermined | No direct evidence of adversarial tooling or intent |
| Data accessed or exfiltrated | Not established | 5140 alone is insufficient |

## Escalation triggers

Escalate urgently if investigation identifies:
- Unauthorized task creation/modification or suspicious task action.
- Malicious process execution or command line.
- File access, modification, or transfer inconsistent with backup operations.
- Authentication from additional unexpected hosts.
- Privileged activity or lateral movement.
- Evidence of credential theft or persistence.

## L1 handling

Preserve evidence, continue approved read-only investigation, document the gaps, and hand over to L2. Any account restriction, host isolation, or credential reset must follow the response runbook and be coordinated with the appropriate service owner.
