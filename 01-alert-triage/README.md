# Project 01 – SOC Alert Triage & Investigation

**Scenario:** Northstar Financial Services  
**Case ID:** NS-2026-001  
**Role simulated:** SOC Analyst L1  
**Environment:** Synthetic Windows domain and endpoint telemetry  
**Investigation status:** Inconclusive; escalated for L2 investigation  
**Data classification:** Fictional training data

## 1. Executive overview

This case study investigates an alert titled **Multiple Failed Logins Followed by Successful Authentication**. Twelve failed network logon attempts targeting the `svc-backup` service account were followed by a successful authentication from a finance workstation that was not listed as the authorized backup server. The account then accessed the `Backup$` network share.

The evidence confirms a sequence of failed authentication attempts, a successful network logon, and a subsequent network-share access event. It does **not** establish that files were read, modified, copied, or exfiltrated, nor does it establish that the account or domain controller was compromised.

Investigation identified plausible alternative explanations, including stale credentials following a password change and a scheduled task on the source workstation. However, the observed 15-second failure cadence does not match the task's 15-minute schedule. The task's configuration, execution details, and ownership were not available in the supplied evidence.

**Preliminary assessment:** Suspicious activity; cause undetermined.  
**Preliminary severity:** Medium, subject to the organization's severity matrix and L2 validation.  
**Disposition:** Escalated; not closed as benign or confirmed malicious.

## 2. Learning objectives

- Triage a high-priority authentication alert.
- Interpret Windows Security Events 4624, 4625, and 5140.
- Explain Logon Type 3, NTLM, Status/SubStatus, and Logon IDs.
- Build and qualify competing threat hypotheses.
- Correlate authentication and network-share events.
- Assess severity and confidence separately.
- Map observed and hypothesized behavior to MITRE ATT&CK carefully.
- Produce a concise, escalation-ready incident report.

## 3. Environment

| Asset | Role | Address |
|---|---|---|
| `NS-DC01` | Windows Server 2022 domain controller | `10.10.20.10` |
| `WKST-044` | Finance workstation; source of observed authentication | `10.10.20.55` |
| `NS-BACKUP01` | Authorized backup server | `10.10.20.40` |

Domain: `NORTHSTAR.LOCAL`  
Account: `svc-backup`  
Expected backup window: 02:00–02:30 UTC

The supplied asset inventory identifies `NS-BACKUP01` as the authorized backup server. It does not establish that `WKST-044` is authorized to use the service account.

## 4. Key findings

1. Twelve Event 4625 failures targeted `svc-backup` from `10.10.20.55`.
2. The failures occurred at 15-second intervals from 02:14:03 to 02:16:48 UTC.
3. An Event 4624 success followed at 02:17:12 UTC.
4. The successful event recorded Logon Type 3 and NTLM.
5. Event 5140 recorded access to `\\*\\Backup$` at 02:18:01 UTC.
6. The 4624 `TargetLogonId` and 5140 `SubjectLogonId` both contain `0x7A31F2`, directly correlating those events to the same logon session on the same computer.
7. The account password had reportedly been changed three days earlier; the backup configuration was reportedly updated on the same day.
8. A scheduled task named `BackupStatusCheck` was present on `WKST-044`, configured to run every 15 minutes under `svc-backup`. Its last recorded execution was 02:14 UTC.
9. The task's 15-minute schedule does not, by itself, explain authentication failures occurring every 15 seconds.

## 5. Investigation workflow

| Phase | Activity | Output |
|---|---|---|
| 1 | Initial triage | Alert summary and initial priority |
| 2 | Windows event analysis | Event interpretation and limitations |
| 3 | Threat identification | Competing hypotheses |
| 4 | Event correlation | Timeline and session correlation |
| 5 | Verdict and severity | Preliminary disposition and escalation decision |
| 6 | Incident reporting | Structured incident report |
| 7 | Mock interview | Demonstration of investigation and communication skills |

## 6. Repository contents

- `evidence/` – synthetic evidence register and asset inventory.
- `investigation/` – phase-by-phase analysis.
- `report/` – consolidated incident report.
- `queries/` – illustrative Microsoft Sentinel KQL queries.
- `screenshots/` – reserved for genuine lab screenshots; no fabricated screenshots are included.
- `lessons-learned.md` – limitations, follow-up work, and learning outcomes.

## 7. Important limitations

This is a bounded training scenario. The evidence package does not include the complete raw EVTX files, endpoint process telemetry, task XML/history, file-level auditing, packet capture, backup application logs, or full identity-provider logs. Findings are therefore limited to the supplied synthetic records.

A network-share connection event (5140) is not proof of file access or data exfiltration. A successful authentication after failed attempts is not, by itself, proof of brute force or malicious activity.

## 8. References

- Microsoft – [Event 4624: An account was successfully logged on](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624)
- Microsoft – [Event 4625: An account failed to log on](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4625)
- Microsoft – [Event 5140: A network share object was accessed](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-5140)
- Microsoft – [Advanced security audit policy settings](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/advanced-audit-policy-configuration)
- MITRE ATT&CK – [Brute Force (T1110)](https://attack.mitre.org/techniques/T1110/)
- NIST – [SP 800-61 Rev. 2, Computer Security Incident Handling Guide](https://csrc.nist.gov/pubs/sp/800/61/r2/final)

---
**Disclaimer:** All case details are synthetic and for defensive education only.
