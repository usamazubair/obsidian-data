---
tags: [ebm, business-logic, outlet-visit]
---
# Issue Questions

The outlet visit form builds **one question per open issue** of the shop, from the brand lists ([[Shop Issue Flags]], [[SKU and Brands Section]]).

| Question title | Hint | Priority | Order |
|---|---|---|---|
| "<brand> — Stockout" | "Confirm shelf and backroom stock" | **high** for the brand(s) with the most stocked-out days, else medium | by stocked-out days, most first |
| "<brand> — Stockout Soon" | "Check quantity and replenishment" | medium | – |
| "<sku> — Assortment" | "Verify listing and shelf availability" | medium | not de-duplicated |

## Answer choices
- **Resolved**
- **Follow-up required** → opens 3 sub-questions:
  - text: "What needs to happen next?"
  - radio: **Due: next visit** / **Due: next call**
  - date: due date
- **Not applicable**
- **Incorrect alert**

Choosing *Follow-up required* creates a follow-up on submit ([[Follow-up Lifecycle]]).

## Question ids
From `Date.now()`, incremented by 1 for each question.

API: [[GET Outlet Visit Form]] · [[POST Submit Outlet Visit]]

## My notes
-
