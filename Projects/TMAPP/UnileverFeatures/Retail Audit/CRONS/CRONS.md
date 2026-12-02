---
tags: [retail-audit, index, cron]
---
# CRONS

Both run only when `EXECUTE_CRON=true` on the server. Time zone: Asia/Karachi. Code: `safety-audit-report.service.ts` + `audit-report.ts`.

| Cron | Schedule | What |
|---|---|---|
| [[Process Submissions Cron]] | every 5 min (`0 */5 * * * *`) | new submissions → user report + distribution report |
| [[Hourly Sweep Cron]] | every hour at :15 (`0 15 * * * *`) | every TM + distribution → distribution report |

## Steps they share
1. [[Claim Submission]]
2. [[Build User Report]]
3. [[Rebuild Distribution Report]]

Run them by hand: [[POST Run Reports Now]], [[POST Test Run TM]], [[POST Test Run Report]].

## Why a cron
The AI checks are slow (OWLv2 ~20 s per photo), so the app never waits. The dashboard only reads the two report collections the crons write, so it stays fast.

## My notes
- 
