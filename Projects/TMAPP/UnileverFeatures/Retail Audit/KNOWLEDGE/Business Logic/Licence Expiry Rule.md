---
tags: [retail-audit, business-logic]
---
# Licence Expiry Rule

Same for licence and learner permit.

1. **Expiry date on the card** — the date after a label like `Expiry`, `Exp`, `Valid`, `Valid Upto`, `Up To` (OCR spellings too).
   - If the row has several dates, the **latest** one after the label is the expiry (issue/birth dates are earlier).
   - Compare with today (Pakistan): year → month → day, only as deep as needed.
2. **Learner with no expiry printed** — issue date + **6 months** (Punjab, KPK, Balochistan) or **1 year** (Sindh). Province = first one named on the card, default Punjab.
3. **Nothing usable** → `unreadable` → fails: "expiry date could not be read clearly. Please retake…"

| Result | Message |
|---|---|
| valid | pass |
| expired | "Licence is expired. Please use a valid licence." |
| unreadable | retake photo |

Reading the dates: [[Licence Reading]].

## My notes
- 
