---
tags: [retail-audit, ai]
---
# Photo Check Chain

Runs in [[Build User Report]] only if [[Answer Rules]] passed. Photos are read from S3.

Each step is a **gate**: the first that fails stops the rest, which are saved as `not_checked` — "X not valid, Y not tested" (not reasons).

| # | Check | Photo | Tool | Pass |
|---|---|---|---|---|
| 1 | Motorcycle | motorcycle_picture | [[COCO-SSD Motorcycle Detector]] | score ≥ 0.5 |
| 2 | Number plate | motorcycle_picture | [[EasyOCR Text Reader]] → [[Number Plate Reading]] | plate found **and** matches [[Bike Number Rule]] |
| 3 | Side mirrors | side_mirrors photo | [[OWLv2 Part Detector]] | ≥ 1 mirror |
| 4 | Indicators | indicators photo | [[OWLv2 Part Detector]] | ≥ 1 indicator |

- **Helmet**: no photo check, the answer is trusted.
- **Licence**: already checked in the app ([[POST Validate Licence]]), not again here.
- Photo missing → `missing` = a reason, e.g. "Motorcycle photo missing".
- `BYPASS_PHOTO_VALIDATION=true` → all 4 `not_checked` ("Photo validation bypassed") and they pass.

## Statuses
`passed` · `failed` (reason) · `missing` (reason) · `not_checked` (no reason)

Result saved in `photoChecks` → [[GET Dashboard User Report]]. Final status: [[Audit Result Rule]].

## My notes
- 
