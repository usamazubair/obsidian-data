---
tags: [retail-audit, cron, cron-step]
---
# Claim Submission

Step 1 of the [[Process Submissions Cron]].

## A submission is ready when
- `type: retail-audit-form` and `isValidate: false`
- **not locked**, or its lock (`validationLockedAt`) is older than **10 min** — a crashed run gets retried
- **and** either every question has at least one photo, **or** it was submitted more than **30 min** ago

## How
- One `findOneAndUpdate` that sets `validationLockedAt = now` — atomic, so two servers never take the same submission.
- Oldest `submittedAt` first.

## Why the 30 minutes
Photos come after submit ([[POST Upload Photos]]). The cron waits for them. After 30 min it runs anyway, and a missing photo becomes a reason ("Motorcycle photo missing").

## My notes
- 
