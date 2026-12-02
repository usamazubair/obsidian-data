---
tags: [retail-audit, api, dashboard-api]
method: GET
path: /safety-audit/dashboard/month-wise
---
# GET Dashboard Month-wise

`GET /safety-audit/dashboard/month-wise?year=2026&groupBy=distribution`

## Params
| Param | |
|---|---|
| year | default this year (Pakistan time) |
| groupBy | `city` / `tm` / `distribution` (default) / `user` |
| search, sortBy, sortOrder, page, limit | optional |
| link ids | see [[Dashboard Scope and Filters]] |

## Logic
1. Reads user reports with `conductedAt` in the year (Pakistan months).
2. Groups by TM + distribution + person + month; keeps payroll pairs only.
3. One row per `groupBy` level; 12 cells: audits, passed, `percent` = passed ÷ audits.
4. `average` = average of the month percents that have audits.
5. `overall` = all rows together.
6. Each month in `months[]` has `startDate`/`endDate`, so a clicked cell = row ids + those dates on any other dashboard API.
7. **Ignores startDate/endDate** — always a full year.
8. Default sort: lowest `average` first. No page/limit → all rows.

## My notes
- 
