---
tags: [ebm, cron]
schedule: "00:00 daily"
name: stale-data-cleanup
---
# Stale Data Cleanup Cron

**Name:** `stale-data-cleanup` — **Schedule:** `0 0 0 * * *` (midnight PKT). All tenants, EBM included. Only when `EXECUTE_CRON=true`.

## Logic (on `tmg-user`)
- Remove **devices** signed in more than **30 days** ago.
- Remove **refresh tokens** created more than **30 days** ago.
- Remove **history refresh tokens** rotated more than **10 days** ago.
- Delete `tmg_activity_logs` older than the 1st of the month two months back.
- Delete UNILEVER admin / consolidation jobs older than 30 days.
- Matches both real dates and old ISO-string dates.

Separate: `log-cleanup` (midnight) deletes old log files on the server.

## My notes
- 
