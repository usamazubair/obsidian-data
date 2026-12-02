---
tags: [ebm, business-logic, follow-ups]
---
# Follow-up Buckets and Types

## Buckets (by local day of `dueDate`)
| Bucket | Tag text |
|---|---|
| Overdue | "Overdue N day(s)" |
| Today | "Due today" |
| Upcoming | "Wed 18 Nov - next visit" |

## `dueStatus` (type)
| `dueType` | `dueStatus` | Phone |
|---|---|---|
| `due-shop-close` | **Missed** | – |
| `due-next-visit` | **Visit** | – |
| `due-next-call` | **Call** | `phone_number` filled only here |

## Footer text
"Added on 17 Nov – Follow-up visit/call scheduled for 18 Nov (Wed)"

## Filter chips
All · Call · Visit · Missed · Overdue · Today · Upcoming
> Call / Visit / Missed currently return **400** — see [[Known Issues]].

Lifecycle: [[Follow-up Lifecycle]]
API: [[GET Home Follow-ups]]

## My notes
-
