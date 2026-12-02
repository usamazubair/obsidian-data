---
tags: [retail-audit, ai]
---
# EasyOCR Text Reader

**Library:** EasyOCR (Python, PyTorch; CRAFT text finder + CRNN text reader), English, CPU.
**Server:** `src/helper/easyocr/server.py` on `127.0.0.1:5055`. Client: `easyocr-client.ts`.

## How it runs
1. First OCR call starts the Python server (or reuses one already running on the port).
2. Waits up to 2 min for it to be healthy (model load).
3. If it dies, the next call starts it again.
4. `POST /detect-text` with the image bytes → list of text lines.

## Image prep (server side)
- Apply the phone's rotation tag (EXIF), so text isn't read sideways.
- Shrink to max **1600 px** on the long side (big speed win, text still readable).

## Used by
- [[Licence Reading]] — in [[POST Validate Licence]]
- [[Number Plate Reading]] — in the cron

## Settings
`EASYOCR_PYTHON` = which Python to use (e.g. a venv on old servers). [[AI Settings]]

## My notes
- 
