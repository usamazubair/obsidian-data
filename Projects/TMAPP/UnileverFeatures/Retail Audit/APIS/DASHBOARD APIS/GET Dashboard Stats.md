---
tags: [retail-audit, api, dashboard-api]
method: GET
path: /safety-audit/dashboard/stats
---
# GET Dashboard Stats

`GET /safety-audit/dashboard/stats` — the cards at the top.

Filters: [[Dashboard Scope and Filters]].

## Logic
Loads the period's reports, builds people and distributions, then counts:

| Card | How |
|---|---|
| usersCompliantPercent | Compliant ÷ (Compliant + Non Compliant) people |
| compliantUsers / nonCompliantUsers / notAuditedUsers | [[Dashboard Person Status]] |
| usersInScope, auditedUsers | all people / audited people |
| compliantDistributions, totalDistributions, nonCompliantDistributions | [[Dashboard Distribution Status]] |
| auditsDone | audits in the period |
| auditsPassedPercent | Compliant audits ÷ audits |
| evidenceImages | photos uploaded |
| userPassRateThreshold | 80 |

Returns `period`, `filters`, `cards`.

## My notes
- 
