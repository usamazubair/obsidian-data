---
tags: [ebm, business-logic, route-detail]
---
# Shop Filters and Sorting

Shops tab of a route.

## Issue filter (`issueType`)
- Several values are **OR'd** (a shop matching any one is kept).
- Stockout / Stockout Soon / Assortment use the flags in [[Shop Issue Flags]].
- **Productivity** = `productivity_status === false`.

## Visited
A shop is "visited" when there is any `ebm-outlet-survey` by **this user's email** on this **route, city and category**. Missed visits do **not** count ([[Visit Types and Visited Rule]]).

## Sort options
| Sort | Rule |
|---|---|
| Distance | nearest first, shops without a location **last** ([[Distance Rule]]) |
| Priority | `total_issues` desc |
| MTD Sales | `sales_by_value` desc |
| Name A-Z | alphabetical |

## Counts
The tab counts (all / per issue / visited) are taken **before** filtering, so they don't change when a filter is picked.

API: [[GET Route Shops Tab]]

## My notes
-
