# SOC Analyst L1 Portfolio

A practical, defensive cybersecurity portfolio documenting security monitoring, alert triage, Windows event analysis, investigation, threat hypotheses, incident reporting, and detection engineering.

## Projects

| Project | Focus | Status |
|---|---|---|
| [01 – SOC Alert Triage & Investigation](01-alert-triage/README.md) | Windows authentication investigation, event correlation, severity assessment, MITRE ATT&CK mapping, and escalation reporting | Completed case study |

### Featured Deliverable

**SOC Incident Investigation Report – NS-2026-001**

A detailed incident report documenting the investigation of repeated failed logins followed by successful authentication, including:

- Windows Security Event IDs 4625, 4624, and 5140 analysis
- Evidence correlation and event timeline
- Threat hypotheses and MITRE ATT&CK mapping
- Severity assessment and escalation decision
- Recommended investigative and containment actions
- Investigation limitations and official references

**[View the Incident Investigation Report (PDF)](01-alert-triage/report/SOC_Incident_Report_NS-2026-001.pdf)**

## Approach

This portfolio emphasizes evidence-based analysis:

- Separate observed facts from hypotheses and assumptions.
- Correlate events using timestamps, host identity, account identity, and session identifiers.
- Avoid declaring an incident confirmed when the available evidence does not support that conclusion.
- Document investigative limitations and recommended next steps.
- Use synthetic data for demonstrations. No real customer or employer data is included.

## About the Author

Cybersecurity graduate with a background in IT/network administration and hands-on defensive security labs. Interested in SOC operations, security monitoring, incident investigation, and detection engineering.

## Disclaimer

All organizations, people, hostnames, IP addresses, events, and timestamps in these case studies are fictional or synthetic and are used for educational purposes only. This repository is not affiliated with any real organization.