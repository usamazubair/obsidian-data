---
tags: [ebm, business-logic, routes]
---
# Route Cards and Market Visit

One card per scoped route ([[Roles and Route Scoping]]), from the route summary files.

## Card fields
| Field | Source / rule |
|---|---|
| `route_name`, `total_outlet` | summary |
| 4 issue percentages | stockout, stockout soon, assortment, productivity ([[Shop Issue Flags]]) |
| `average_invoice_value`, `productive_call_per_day`, `lpc` | summary |
| `target`, `progress` | `progress = target_achieved / target × 100` |
| `whitespaces_percentage` | summary |
| region, area, territory | summary org levels, trimmed |
| `todo_count` | shops in the TodoList block |
| `total_red_flags` | summary |
| distance | nearest TodoList shop to the user ([[Distance Rule]]) |

## Market visit card
`marketVisit` = the **first** card with the **highest `total_red_flags`**. It is the route suggested for a market visit ([[POST Submit Market Visit]]).

## Filters
Region / area / territory options are built from **all** scoped cards (before filtering), sorted.

## Last updated
Taken from the **first** route.

API: [[GET Routes Listing]]

## My notes
-
