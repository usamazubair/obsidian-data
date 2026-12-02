---
tags: [ebm, business-logic, shared]
---
# Shop Issue Flags

Every shop in the data files carries 4 flags:

| Flag | Field | Chip / label | Colour |
|---|---|---|---|
| Stocked out | `stocked_out_status === true` | Stockout | red `#D32F2F` |
| Stockout soon | `to_be_stocked_out === true` | Stockout Soon | orange `#F57C00` |
| Unoptimized assortment | `assortment_status === true` | Unoptimized Assortment / Assortment | purple `#7B1FA2` |
| Low productivity | `productivity_status === false` | Productivity | blue |

## Issue count (`total_issues`, 0–3)
= stockout + stockout soon + assortment. **Low productivity is not counted** (removed on request). Same number on Home, Shops tab, Shop Details and Follow-ups.

## Brand lists behind the flags
- `curr_oos_brands` — brands out of stock now
- `tobe_stockedout_brands` — brands running out soon
- `missed_skus` — recommended SKUs not stocked
Home chips and Shop Details labels are built from these **lists**, not the booleans (real data has shops where the boolean says false but the list has a brand).

## Density (Home)
3 issues → **Urgent**, 2 → **High**, 1 → **Medium**, 0 → none.

## Worst issue (Map pin colour)
Stocked Out > Stockout Soon > Assortment > Productivity > none (green).

Used by: [[GET Home Details]], [[GET Route Shops Tab]], [[GET Route Map Tab]], [[GET Shop Details]], [[GET Home Follow-ups]], [[Issue Questions]].

## My notes
- 
