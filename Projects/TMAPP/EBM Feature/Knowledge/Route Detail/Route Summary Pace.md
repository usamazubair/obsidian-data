---
tags: [ebm, business-logic, route-detail]
---
# Route Summary Pace

Summary tab of a route.

## Sales pace
```
pace            = today / daysInMonth × 100
percentAchieved = to_date_sales / target × 100
diff            = pace − percentAchieved
```
| diff | Label | Colour |
|---|---|---|
| > 0 | "X pts behind pace" | red |
| < 0 | "X pts ahead of pace" | green |
| 0 | "On pace" | – |

## Day calendar
Each day of the month is one of: **Upcoming**, **Sale day**, **Sunday**, **No sale**.

## Productivity
Compared with its target: "X pts short", "X pts ahead" or "On target".

## Total outlets
Length of the summary **Listing** block, else `eco`.

API: [[GET Route Summary Tab]] · Home version: [[Relative Target]]

## My notes
-
