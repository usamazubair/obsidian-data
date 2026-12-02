---
tags: [retail-audit, api, dashboard-api]
method: GET
path: /safety-audit/dashboard/hierarchy
---
# GET Dashboard Hierarchy

`GET /safety-audit/dashboard/hierarchy`

Filters: [[Dashboard Scope and Filters]].

## Logic
Tree: **City → TM → Distribution → Supervisors + DSRs**, sorted by name.
- Each City and TM: `totalDistributions`, `compliantDistributions`, `compliantUsers`, `nonCompliantUsers`, `notAuditedUsers`.
- Each distribution: `status` ([[Dashboard Distribution Status]]), `compliancePercent`, counts, `supervisors[]`, `dsrs[]`.
- Each person: `userId`, `status` ([[Dashboard Person Status]]), `passRate`, `audits`, `lastAuditedAt`, `lastUserReportId` → [[GET Dashboard User Report]].
- `totals`: cities, tms, distributions, supervisors, dsrs.

## My notes
- 
