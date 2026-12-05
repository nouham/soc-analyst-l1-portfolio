# Illustrative Microsoft Sentinel KQL Queries

These queries are starting points for investigation, not guaranteed drop-in queries. Table names and field availability depend on the connector, workspace configuration, and data normalization. Confirm your schema in the target workspace before use.

## 1. Failed and successful logons for the account

```kusto
SecurityEvent
| where TimeGenerated between (datetime(2026-11-28 02:00:00) .. datetime(2026-11-28 02:30:00))
| where TargetAccount =~ "svc-backup"
| where EventID in (4624, 4625)
| project TimeGenerated, Computer, EventID, TargetAccount,
          IpAddress, WorkstationName, LogonType,
          AuthenticationPackageName, Status, SubStatus,
          TargetLogonId
| order by TimeGenerated asc
```

## 2. Investigate source workstation activity

```kusto
SecurityEvent
| where TimeGenerated between (datetime(2026-11-28 02:00:00) .. datetime(2026-11-28 03:00:00))
| where IpAddress == "10.10.20.55"
   or WorkstationName =~ "WKST-044"
| project TimeGenerated, Computer, EventID, TargetAccount,
          IpAddress, WorkstationName, ProcessName,
          CommandLine, EventData
| order by TimeGenerated asc
```

Some fields in this projection may not exist in a particular `SecurityEvent` schema. Remove or replace unavailable fields after checking the table schema.

## 3. Find share-access events

```kusto
SecurityEvent
| where TimeGenerated between (datetime(2026-11-28 02:00:00) .. datetime(2026-11-28 03:00:00))
| where EventID in (5140, 5145, 4663)
| where SubjectAccount =~ "svc-backup"
   or Account =~ "svc-backup"
| project TimeGenerated, Computer, EventID, SubjectAccount,
          IpAddress, ShareName, RelativeTargetName,
          AccessMask, SubjectLogonId
| order by TimeGenerated asc
```

Field names vary across Windows event collection methods. Validate them before running.

## 4. Hunt for the source IP across authentication events

```kusto
SecurityEvent
| where TimeGenerated > ago(7d)
| where IpAddress == "10.10.20.55"
| where EventID in (4624, 4625)
| summarize Events=count(),
            Accounts=make_set(TargetAccount),
            Hosts=make_set(Computer)
  by bin(TimeGenerated, 1h), EventID
| order by TimeGenerated desc
```

## Investigation notes

- Use a narrow time range first, then expand.
- Confirm time zone and clock synchronization.
- Do not assume every Windows field is populated in every connector.
- Keep the original event available for validation.
- A query result is evidence to investigate, not automatically a verdict.

Reference: [Microsoft Sentinel – Kusto Query Language overview](https://learn.microsoft.com/en-us/azure/sentinel/kusto-overview)
