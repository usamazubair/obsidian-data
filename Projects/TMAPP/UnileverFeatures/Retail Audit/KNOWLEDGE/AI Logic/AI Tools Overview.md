---
tags: [retail-audit, ai]
---
# AI Tools Overview

All AI runs **on our own server**. No paid cloud AI.

| Tool | What it is | Used for | Where | Runs in |
|---|---|---|---|---|
| [[COCO-SSD Motorcycle Detector]] | TensorFlow object detector (80 everyday objects) | is there a motorcycle | Node, inside the app | cron |
| [[EasyOCR Text Reader]] | Python OCR for photos of real scenes | licence text, number plate text | local server, port 5055 | validate API + cron |
| [[OWLv2 Part Detector]] | Google open-vocabulary detector (finds things from a text phrase) | side mirrors, indicators | local server, port 5056 | cron |

## Where each check happens
| Check | Tool | When |
|---|---|---|
| Is it a licence / learner permit, name, expiry | EasyOCR → [[Licence Reading]] | [[POST Validate Licence]] (app waits) |
| Motorcycle | COCO-SSD | [[Process Submissions Cron]] |
| Number plate + bike number | EasyOCR → [[Number Plate Reading]] | cron |
| Side mirrors, indicators | OWLv2 | cron |
| Helmet | **no AI** — the answer is trusted | – |

Order and gates: [[Photo Check Chain]]. Switches: [[AI Settings]].

## History
- Licence/plate first used tesseract.js (failed on full bike photos), then AWS Rekognition (credentials invalid), then **EasyOCR**.
- Mirrors/indicators had small trained TensorFlow models; replaced by **OWLv2** (kept as fallback).

## My notes
- 
