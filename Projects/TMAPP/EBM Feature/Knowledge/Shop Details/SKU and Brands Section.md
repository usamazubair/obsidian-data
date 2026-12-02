---
tags: [ebm, business-logic, shop-details]
---
# SKU and Brands Section

| Block | Source |
|---|---|
| `recommended` | suggested SKUs, each with a **missing** flag (in `missed_skus`) |
| `minimumOrder` | OOS brands + missed SKUs, with `minimum_orders` |
| `estimatedOnFloor` | current SKUs in the shop |
| `currentSkuMix` | contribution % per SKU (often 0 in the data) |
| `stockedOutDays` | days each brand has been out of stock |
| `stockoutSoonDaysLeft` | days left before each brand runs out |

Empty lists show **"None"**.

The same brand lists drive the visit questions: [[Issue Questions]].
Health: [[Outlet Health and Key Numbers]] · API: [[GET Shop Details]]

## My notes
-
