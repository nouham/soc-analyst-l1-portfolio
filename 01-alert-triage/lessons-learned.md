# Lessons Learned

## What this case reinforced

1. **A high-priority alert is not a confirmed incident.** Validate the raw events and context before reaching a verdict.
2. **SubStatus matters.** The generic 4625 failure status becomes more informative when interpreted with SubStatus `0xC000006A`.
3. **Logon Type 3 is a network logon.** It is not an interactive desktop session and is not inherently malicious.
4. **Session identifiers improve correlation.** The matching 4624 Target Logon ID and 5140 Subject Logon ID provide a direct same-session link when the events are from the same host.
5. **A share connection is not proof of data theft.** File-level and network telemetry are required to assess actual access and transfer.
6. **Competing hypotheses matter.** Stale credentials and automation should be tested, not accepted as explanations without evidence.
7. **Severity and confidence are different.** The potential business impact can justify escalation even when confidence in malicious intent is low.
8. **Escalation quality matters.** A useful handover identifies confirmed facts, hypotheses, missing evidence, and recommended next steps.

## Evidence that would most improve this investigation

- Complete raw Windows event exports.
- Scheduled task XML, history, creator, and change records.
- Endpoint process tree and command-line telemetry.
- File-level share auditing and backup application logs.
- Network flow records.
- Service-account privilege and dependency inventory.
- Historical authentication baseline and approved change records.

## Personal development actions

- Practice building and validating KQL queries against a real Sentinel schema or a representative lab dataset.
- Investigate Windows Event Logs directly from exported EVTX files.
- Build a small endpoint telemetry lab using Sysmon and Defender-compatible data sources.
- Practice writing concise L1-to-L2 handovers and client updates.
- Revisit ATT&CK mappings whenever new evidence changes the working hypothesis.
