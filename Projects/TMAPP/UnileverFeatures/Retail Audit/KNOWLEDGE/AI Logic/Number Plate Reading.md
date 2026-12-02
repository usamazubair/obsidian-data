---
tags: [retail-audit, ai]
---
# Number Plate Reading

Step 2 of the [[Photo Check Chain]], on the **motorcycle photo**. Text from [[EasyOCR Text Reader]]. Code: `vision.ts → detectPlateText / findPlate`.

## Find the plate in the text
1. Upper case the text.
2. Remove **province words** (PUNJAB and OCR variants, PANJAB, SINDH, BALOCHISTAN, KHYBER, PAKHTUNKHWA, ISLAMABAD, KASHMIR, GILGIT, BALTISTAN) — so "PunjAB" isn't read as letters `JAB`.
3. Find every plate shape: **2–3 letters**, optional **2-digit year** + optional **series letter**, then **3–4 digits** (O/D/Q/I/L/S/B/Z/G/T fixed to digits).
4. Skip a shape that is a **model badge** with no year (CD70, CD125, YBR125, GS150, …) — so `CD-125` isn't taken as the plate.
5. Score each: +2 if it has a year, +1 if 4 digits. Best wins.
6. Output: `LER-13A-5447` or `ART-4693`.

## Then
- No plate → **failed**: "Number plate not visible in the motorcycle photo"
- Plate found → compare with the bike number: [[Bike Number Rule]]
- Saved: `plate`, `detectedText` (everything OCR read), `expectedBikeNumber`.

## Known limits
- Small or blurry plates in a far shot may not be read.
- Read once on the full photo (a zoom pass was tried and reverted).

## My notes
- 
