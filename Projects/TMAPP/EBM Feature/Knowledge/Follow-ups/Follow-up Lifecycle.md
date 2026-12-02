---
tags: [ebm, business-logic, follow-ups]
---
# Follow-up Lifecycle

## How a follow-up is created
| Source | Saved as | `dueType` | Due date |
|---|---|---|---|
| Outlet visit submit with a `followUp` answer array ([[POST Submit Outlet Visit]]) | `formData.type = follow-up` | `due-next-visit` or `due-next-call` (from the "Due:" radio) | the answer that parses as a date |
| Missed visit with `dueDate` ([[POST Mark Visit Missed]]) | missed doc | `due-shop-close` | `dueDate` |

A missed visit **without** `dueDate` creates nothing.

## When it is open
A follow-up stays open **only while it is the newest visit to that shop** (newest `ebm-outlet-survey` or follow-up doc).
- A newer outlet visit or a newer follow-up **closes** it.
- A missed visit without `dueDate` does **not** close it.

## What it shows
- **Status labels**: taken from the question title suffix after " — ": Stockout, Stockout risk / Stockout soon, Assortment (see [[Issue Questions]]).
- **Comment**: the free-text answer "What needs to happen next?".

Buckets and chips: [[Follow-up Buckets and Types]]
API: [[GET Home Follow-ups]] · Collections: [[EBM Collections]]

## My notes
-
