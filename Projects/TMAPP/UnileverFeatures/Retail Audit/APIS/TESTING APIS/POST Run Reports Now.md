---
tags: [retail-audit, api, testing-api]
method: POST
path: /safety-audit/reports/run
---
# POST Run Reports Now

`POST /safety-audit/reports/run` — no body. **ADMIN / SUPER_ADMIN only** (else 403).

## Logic
Runs both crons right now, even when `EXECUTE_CRON` is not true:
1. [[Process Submissions Cron]] (up to 100 ready submissions).
2. [[Hourly Sweep Cron]] (every TM + distribution).

If one is already running on this server, it returns `{skipped: "already running"}` for that part.

## Response
`{ submissions: {processed, failed}, distributions: {distributions: <count>} }`

## My notes
- 
