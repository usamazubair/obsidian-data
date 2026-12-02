# 📄 FILE: Screens/S7 Photo Upload.md

---
tags: [retail-audit, screen]
step: 7
---
# S7 Photo Upload

**When:** right after submit.

**API:** [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/APIS/API Upload Photos]]. All 5 photos in one call.

## Logic
- Each file is paired with `{questionId, subQuestionId}` in the same order.
- Server replies at once and stores to S3 in the background.
- A slot that already has a photo is skipped, so a failed upload can be sent again.
- The cron waits until every question has a photo, or 30 minutes ([[Claim Submission]]).

**Next:** [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Screens/S8 Result]]

## My notes
- 
