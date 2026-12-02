---
tags: [retail-audit, api, dashboard-api]
method: GET
path: /safety-audit/dashboard/distributions
---
# GET Dashboard Distributions

`GET /safety-audit/dashboard/distributions`

## Params
Link ids and period ([[Dashboard Scope and Filters]]), plus `search`, `status` (Compliant / Non Compliant), `sortBy`, `sortOrder`, `page` (default 1), `limit` (default 15, max 200).

## Logic
- One row per **TM + distribution** in the period.
- `status`: [[Dashboard Distribution Status]].
- `compliantUsers`, `nonCompliantUsers`, `notAuditedUsers`, `audits`, `passedAudits`, `compliancePercent`, `auditsPassedPercent`.
- `search` looks in distributor name/code, city, area, territory, TM name.
- Default sort: lowest `compliancePercent` first.

## My notes
- 
