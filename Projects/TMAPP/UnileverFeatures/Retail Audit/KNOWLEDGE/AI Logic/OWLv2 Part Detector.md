---
tags: [retail-audit, ai]
---
# OWLv2 Part Detector

**Model:** `google/owlv2-base-patch16-ensemble` (Google, Apache 2.0). Finds objects described by a **text phrase**.
**Server:** `src/helper/owlv2/server.py` on `127.0.0.1:5056`. Client: `owlv2-client.ts`, used by `part-detector.ts`.

## Phrases searched
- `a motorcycle`, `a headlight`
- Side mirrors: `a side mirror`, `a rear view mirror`
- Indicators: `a turn signal light`, `an orange motorcycle indicator light`

## Logic per part photo
1. One OWLv2 pass per photo (shared by mirrors and indicators).
2. Keep part boxes with score ≥ **0.3** (mirrors) / **0.25** (indicators).
3. Merge duplicate boxes from the two phrases (overlap ≥ 40%).
4. Indicators: drop a box that is really the **headlight**.
5. If a motorcycle is found (score ≥ 0.25), the part must **sit on the bike** (bike box widened 10% each side, raised 25%) and be **small** (< 15% of the bike). Close-up with no whole bike → any part box counts.
6. ≥ 1 part → **passed** ("Side mirrors detected (2 found)"), else **failed**.

## Accuracy (121 test photos)
- Side mirrors: 92% (found 24/25, rejected 78/89)
- Indicators: 84% (found 22/31, rejected 59/61)

## Speed / setup
- ~**20 s per photo** on CPU → cron only.
- First start may download the model (~620 MB); startup timeout 10 min, request timeout 3 min.
- If OWLv2 errors, the error is thrown → the submission is retried later (not skipped).

## Fallback
`OWLV2_ENABLED=false` → old TensorFlow part models in `models/safety-audit/<part>/` if present, else `not_checked`. [[AI Settings]]

Used in [[Photo Check Chain]] steps 3 and 4.

## My notes
- 
