---
tags: [retail-audit, api, testing-api]
method: POST
path: /safety-audit/test/run-tm
---
# POST Test Run TM

`POST /safety-audit/test/run-tm` — any logged-in user.

## Body
```json
{ "email": "tm@unilever.com", "reprocess": true, "ai": true }
```
| Field | Default | |
|---|---|---|
| email | required | the TM |
| reprocess | true | also redo submissions already processed |
| ai | true | run AI photo checks even if `BYPASS_PHOTO_VALIDATION=true` |

## Logic
The whole cron, for **one TM**, for the **current month**, now:
1. All this TM's submissions this month (only unprocessed ones if `reprocess: false`).
2. Each one → [[Build User Report]] + [[Rebuild Distribution Report]]. **No 30-minute photo wait**: whatever photos are uploaded are checked.
3. Rebuild every payroll distribution of this TM (+ any it submitted for).

## Response
`window`, `aiChecks`, `submissions[]` (status, reasons, failedChecks, photoChecks, tookMs, error), `distributions[]` (the distribution reports).

## My notes
- 
