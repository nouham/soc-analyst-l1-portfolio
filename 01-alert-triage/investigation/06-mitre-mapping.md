# 06 – MITRE ATT&CK Mapping

ATT&CK mapping describes observed or hypothesized behavior. A mapping is not proof that an adversary performed the technique.

| Technique | Relationship to case | Confidence |
|---|---|---|
| [T1110 – Brute Force](https://attack.mitre.org/techniques/T1110/) | Repeated failed authentication attempts followed by success are consistent with a possible brute-force scenario | Hypothesis only |
| [T1078 – Valid Accounts](https://attack.mitre.org/techniques/T1078/) | A valid service account authenticated successfully; adversarial use has not been established | Conditional hypothesis |
| [T1053.005 – Scheduled Task/Job: Scheduled Task](https://attack.mitre.org/techniques/T1053/005/) | A scheduled task exists on the source workstation; no evidence establishes that an adversary created or abused it | Context to investigate, not confirmed technique |

## Mapping limitations

- Do not map password spraying (T1110.003) because the supplied evidence does not show attempts against multiple accounts.
- Do not map credential stuffing without evidence of credentials obtained from another breach or reused at scale.
- Do not map phishing or user execution without evidence of a malicious document or delivery vector.
- Do not map scheduled-task persistence as adversarial behavior merely because a scheduled task exists.
- Reassess mappings if process telemetry, task history, identity evidence, or additional host activity becomes available.
