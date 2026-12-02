---
tags: [retail-audit, api, dashboard-api]
method: GET
path: /safety-audit/dashboard/summary
---
# GET Dashboard Summary

`GET /safety-audit/dashboard/summary`

Filters: [[Dashboard Scope and Filters]].

## Logic
- `cards` — same as [[GET Dashboard Stats]].
- `cities[]` — per city: distributions, Compliant distributions, Compliant people, audited people, `compliancePercent` (Compliant ÷ audited). **Worst first.** Blank city = `UNMARKED`.
- `mostFailedChecks[]` — count of each failed check (`Motorcycle`, `Number Plate`, `Side Mirrors`, `Indicators`, `Helmet`, …) across audits, **most first**. Comes from `failedChecks` on each user report ([[Audit Result Rule]]).

## My notes
- 
