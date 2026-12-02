---
tags: [retail-audit, api, dashboard-api]
method: GET
path: /safety-audit/dashboard/users
---
# GET Dashboard Users

`GET /safety-audit/dashboard/users`

## Params
Link ids and period ([[Dashboard Scope and Filters]]), plus `search`, `status` (Compliant / Non Compliant / Not Audited), `role` (Supervisor / Dsr), `sortBy`, `sortOrder`, `page`, `limit`.

## Logic
- One row per **distribution + person**.
- People = everyone on the distribution reports (incl. Not Audited) + anyone with an audit.
- `status`, `passRate`: [[Dashboard Person Status]].
- `audits`, `passedAudits`, `imagesCount`, `lastAuditedAt`, latest `reasons`, `lastUserReportId` → [[GET Dashboard User Report]].
- `supervisorName`: the person if Supervisor, else the distribution's supervisors.
- `search` looks in name, distributor, city, area, territory, TM, supervisor.
- Default sort: lowest `passRate` first.

## My notes
- 
