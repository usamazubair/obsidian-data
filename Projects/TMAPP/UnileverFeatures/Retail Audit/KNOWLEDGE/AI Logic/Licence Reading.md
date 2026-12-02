---
tags: [retail-audit, ai]
---
# Licence Reading

How [[POST Validate Licence]] reads the card. Text from [[EasyOCR Text Reader]].

## 1. Is it a licence or learner permit?
- **Learner** = the text has `LEARN` (also `L3ARN`).
- **Licence** = learner, or any of `DRIV`, `LICENS/LICENC`, `TRAFFIC`, `POLICE`, `DL NO` — loose on purpose, OCR often reads I as L/1/|, O as 0.
- Neither → "Photo does not appear to be a driving licence or learner permit…"

## 2. Right kind?
Compared with the answer: Yes needs a licence (not learner), Learner needs a learner permit. [[Licence Answer Rules]]

## 3. Name
[[Licence Name Rule]] on the whole card text.

## 4. Expiry
[[Licence Expiry Rule]]. Dates read in these shapes:
- `20/09/2029`, `20-09-29`, `20.09.2029`
- `20-SEP-29`, `20 Sep 2029` (Punjab style)
- `09/2029`, `SEP 2029`, `2029` right after the label
- 2-digit year: up to 20 years ahead = 20xx, else 19xx (birth dates)

## Bypass
`BYPASS_PHOTO_VALIDATION=true` → passes without reading. [[AI Settings]]

## My notes
- 
