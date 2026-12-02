---
tags: [retail-audit, cron]
schedule: "every 5 minutes"
name: safety-audit-reports
---
# Process Submissions Cron

**Name:** `safety-audit-reports` — **Schedule:** every 5 minutes (`0 */5 * * * *`, Asia/Karachi).

## Logic
1. Skip if `EXECUTE_CRON` is not `true`.
2. Skip if the previous run is still going on this server.
3. Make sure the indexes exist.
4. Loop, up to **100** submissions per run:
   1. [[Claim Submission]] — take the oldest ready one.
   2. [[Build User Report]] — answers, AI photo checks, status.
   3. [[Rebuild Distribution Report]] — for this TM + distribution + month.
   4. Mark the submission done: `isValidate: true`, `validatedAt`, `responses.status`, `responses.reasons`; remove the lock.
5. A submission that throws: `validationError` saved, counted as failed, retried after its lock expires (10 min).

## Output
`{ processed, failed }`

## Writes
- `tmg-todo-audit-user-report` (one per submission)
- `tmg-todo-audit-report` (one per TM + distribution + month)
- `tmg-survey-submission` (status back on it, used by [[GET Compliance Target]])

## My notes
- 
