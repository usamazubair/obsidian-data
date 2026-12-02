---
tags: [retail-audit, business-logic]
---
# Photo Upload Rules

- Photos are sent **after** submit, all at once: [[POST Upload Photos]].
- Each photo goes to its own question (`questionId` + `subQuestionId`).
- Only the TM who made the submission can add photos.
- One photo per slot. A filled slot is never overwritten → a failed upload can simply be sent again.
- Upload to S3 runs in the background, 3 tries. A photo is saved on the submission **only after** it is in S3.
- The cron waits for all photos, or 30 min. [[Claim Submission]]
- A photo still missing at check time = reason "… photo missing" → Non Compliant.

## The 5 photos
Licence, helmet, side mirrors, indicators, full motorcycle with plate. [[Template IDs]]

## My notes
- 
