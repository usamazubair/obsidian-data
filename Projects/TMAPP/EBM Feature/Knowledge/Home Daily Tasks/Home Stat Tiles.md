---
tags: [ebm, business-logic, home]
---
# Home Stat Tiles

Built from the route summaries of the user's scoped routes ([[Roles and Route Scoping]]).

| Tile | How it is computed |
|---|---|
| Stockout % / Stockout soon % / Assortment % / Productivity % | **average** of each route's field; routes missing the field are skipped |
| Sales, Target | **summed** across routes |
| MRO | `total_mro` summed, ÷ 1000, rounded, shown with sign `K` (dummy value **12345** in the data) |
| Last updated | the **freshest** route value |

## Monthly comparison
- Counts from `monthly_comparison` are summed across routes.
- % change = `(current − previous) / previous × 100`.

## Labels
- "+N shops added in the last month"
- "Target X%"
- "of recommended SKUs"

Related: [[Relative Target]], [[Home Market Share Tile]], [[Shop Issue Flags]]
API: [[GET Home Details]]

## My notes
-
