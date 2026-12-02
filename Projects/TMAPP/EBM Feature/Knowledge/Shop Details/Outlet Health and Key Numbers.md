---
tags: [ebm, business-logic, shop-details]
---
# Outlet Health and Key Numbers

## Outlet health
| Row | Value |
|---|---|
| Productivity | **OK** or **Low** (`productivity_status`) |
| Stocked out | **OK** or "N brand(s)" from `curr_oos_brands` |
| Stockout soon | **OK** or "N brand(s)" from `tobe_stockedout_brands` |
| Assortment | "present of total" — total = `suggested_skus`, present = total − `missed_skus` |

Built from the brand **lists**, not the booleans ([[Shop Issue Flags]]).

## Key numbers
`monthlySales`, `averageInvoiceValue`, `skuPerCall` (= `lpc`), `currentStock`, `lastDropDate`, `lastDropSize`.

## Trends
YTD sales, MTD sales and stock.

## Order timeline
0 or 1 entry (the last drop).

SKUs and brands: [[SKU and Brands Section]]
API: [[GET Shop Details]]

## My notes
-
