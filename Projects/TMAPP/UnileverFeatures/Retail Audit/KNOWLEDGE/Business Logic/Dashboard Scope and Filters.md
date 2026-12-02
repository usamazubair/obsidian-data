---
tags: [retail-audit, business-logic, dashboard]
---
# Dashboard Scope and Filters

Shared by every Dashboard API.

## Data
Reads only `tmg-todo-audit-report` and `tmg-todo-audit-user-report` — no AI, no joins. Only TM + distribution pairs that have people on payroll are shown (payroll pairs cached 5 min).

## Role
| Role | Sees |
|---|---|
| TM | own (`tm.email`) |
| AM | their team (`am.email`) |
| GM | their team (`gm.email`) |
| others | whole tenant |

## Link ids (click anything → filters everything)
| Id | Format |
|---|---|
| cityId | city upper case, `UNMARKED` if blank |
| tmId | TM email |
| distributionId | `<tmEmail>:<distributorId>` |
| userId | `<distributorId>:<resourceId>` |

Old filters still work: `city`, `tm`, `distribution` (code), `user` (resourceId).

## Period
- `startDate` / `endDate` → every month overlapping that range.
- None → the **latest** month that has reports.
- [[GET Dashboard Month-wise]] ignores it (uses `year`).

## Lists
`search`, `status`, `role`, `sortBy`, `sortOrder`, `page` (1), `limit` (15, max 200).

## My notes
- 
