---
tags: [ebm, business-logic, home]
---
# Relative Target

Progress bar on Home.

```
relativeTarget = min(100, sales / target × 100)   (null when target = 0)
todayTarget    = monthly target / daysInMonth
todaySales     = monthly sales  / daysInMonth
```

| Condition | Message | Colour |
|---|---|---|
| target > 0 and sales ≥ target | "Monthly target achieved" | green `#2E7D32` |
| todayTarget = 0 or todaySales ≥ todayTarget | "You are on track" | green `#2E7D32` |
| otherwise | "You are not on target" | red `#D32F2F` |

> Note: `todaySales ≥ todayTarget` is the same test as `sales ≥ target` (both are ÷ daysInMonth), so in practice "You are on track" only shows when the target is 0.

Sales and target are the sums from [[Home Stat Tiles]].
API: [[GET Home Details]] · Similar pace logic per route: [[Route Summary Pace]]

## My notes
-
