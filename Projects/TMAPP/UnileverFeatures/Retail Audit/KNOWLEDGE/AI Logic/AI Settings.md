---
tags: [retail-audit, ai, config]
---
# AI Settings

Environment variables on the server.

| Variable | Effect |
|---|---|
| `EXECUTE_CRON=true` | this server runs the [[CRONS]] |
| `BYPASS_PHOTO_VALIDATION=true` | licence check always passes; cron photo checks marked `not_checked`. Test APIs with `ai: true` still run the AI. |
| `OWLV2_ENABLED=false` | no OWLv2; fallback part models or `not_checked` |
| `EASYOCR_PYTHON` | Python for EasyOCR (default `python3`) |
| `OWLV2_PYTHON` | Python for OWLv2 (default `EASYOCR_PYTHON`, then `python3`) |
| `OWLV2_MODEL` / `OWLV2_DEVICE` / `OWLV2_THREADS` | passed to the OWLv2 server |
| `AWS_BUCKET_NAME` | S3 bucket the cron reads photos from |

## Thresholds (in code)
| Check | Cutoff |
|---|---|
| Motorcycle (COCO-SSD) | 0.5 |
| Side mirrors (OWLv2) | 0.3 |
| Indicators (OWLv2) | 0.25 |
| Motorcycle box for OWLv2 | 0.25 |

## My notes
- 
