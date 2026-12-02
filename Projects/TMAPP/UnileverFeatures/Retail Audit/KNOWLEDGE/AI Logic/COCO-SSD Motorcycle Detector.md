---
tags: [retail-audit, ai]
---
# COCO-SSD Motorcycle Detector

**Library:** `@tensorflow-models/coco-ssd` (MobileNet v2 base) on `@tensorflow/tfjs-node`. Code: `vision.ts → detectMotorcycle`.

## What it does
Finds everyday objects (80 kinds: person, car, motorcycle, bicycle, …) with a score 0–1. No training needed — "motorcycle" is one of its classes.

## Logic
1. Model loaded **once** per server process (first call is slow).
2. Decode the photo (JPEG / PNG / BMP / GIF — **not WebP**).
3. Look for objects (up to 20, min score 0.2). Keep the best `motorcycle` score.
4. Pass if score **≥ 0.5**.
5. Below 0.5 → try the photo turned **90° right**, then **90° left**; best score wins. (Phone photos are often stored sideways.)
6. Fail → `detail: "photo 1500x2000; model saw: person 0.81, bicycle 0.40, …"` (top 3), so we can see what it saw instead.

## Result in the report
`photoChecks.motorcycle` = `{status, score, message, detail?}`
- pass: "Motorcycle detected"
- fail: "Motorcycle photo is not valid (no motorcycle detected)" → the rest is not tested. [[Photo Check Chain]]

## My notes
- 
