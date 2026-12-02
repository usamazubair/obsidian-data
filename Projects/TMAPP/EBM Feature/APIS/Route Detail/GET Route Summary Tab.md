---
tags: [ebm, api]
method: GET
path: /shops/shopsByRoute?type=summary
---
# GET Route Summary Tab

`GET /shops/shopsByRoute?type=summary&city=lahore&route=R123&category=all`

**Purpose:** the route's sales vs target, pace, productivity and outlet alerts.

## Logic
1. Read 3 files in parallel (no Mongo):
   - `routes/route_summary/route_<route>/summary.json` — required, else 404
   - `routes/route_summary/route_<route>/shops_api.json` — for the outlet alert counts
   - `routes/route_<route>/shops_api.json` — only for the To-do count
2. Sales **by value** (Rs) and **by volume**, each with pace. [[Route Summary Pace]]
3. Productivity: target vs to-date, LPC, productive calls/day, day-wise chart.
4. Outlet alerts = count of shops with `zero_outlet_status`, `productivity_status`, `outofstock_status`, `frequency_status`.

## Response
- `route`: routeCode, totalOutlets, shopsCount, todoCount, repName, today, monthName, lastUpdated
- `sales.byValue` / `sales.byVolume`: current, target, label, percentAchieved, balanceTarget, requiredPerDay, avgBillSize, pace, dayWiseSales[]
- `productivity`: target, toDate, diffPoints, sign, label, lpc, productiveCallsPerDay, dayWiseProductivity[]
- `outletAlerts`: zeroSalesOutlets, productiveOutlets, oosOutlets, frequencyAlert

## My notes
- 
