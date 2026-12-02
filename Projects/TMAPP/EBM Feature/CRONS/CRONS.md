---
tags: [ebm, index, cron]
---
# CRONS

EBM has **no cron of its own** for the app screens: Home, Routes, Shops, Map, Summary, Follow-ups and Market Share are worked out **live** on each request from the data files + `tmg-shop-submission`. The data files themselves are produced **outside** this backend (the analytics export). [[Data Files Layout]]

Crons that touch EBM (all in `app.controller.ts`, time zone Asia/Karachi, run only when `EXECUTE_CRON=true`):

| Cron | Schedule | EBM part |
|---|---|---|
| [[Daily Reports Cron]] | 18:30 every day (`0 30 18 * * *`) | all-times TM report (xlsx) + outlet report (json.gz) to S3 |
| [[Stale Data Cleanup Cron]] | 00:00 every day | old devices / tokens of every user (all tenants) |
| [[Process Files Job]] | manual (queue) | none today — steps are commented out |

Not EBM: `cacheReportFiles` (every 10 min) and `send-message` (09:00, 14:00) run for UNILEVER only.

## My notes
- 
