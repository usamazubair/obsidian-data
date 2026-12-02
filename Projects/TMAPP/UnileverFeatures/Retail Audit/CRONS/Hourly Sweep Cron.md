---
tags: [retail-audit, cron]
schedule: "every hour at :15"
name: safety-audit-sweep
---
# Hourly Sweep Cron

**Name:** `safety-audit-sweep` — **Schedule:** every hour at minute 15 (`0 15 * * * *`, Asia/Karachi).

## Why
The 5-minute cron only touches distributions that got an audit. Without the sweep, a distribution nobody audited would never show on the dashboard.

## Logic
1. Skip if `EXECUTE_CRON` is not `true`, or if a sweep is already running on this server.
2. Tenant: **UNILEVER** only.
3. Window = current month. [[Audit Window]]
4. Active TMs = `tmg-user-hierarchy` with `role: TM`, `isActive: true`.
5. Pairs = every payroll row (`project: RETAIL_AUDIT`, has employee code) × each of its `tm_emails` that is active.
6. [[Rebuild Distribution Report]] for every pair, **5 at a time**.
7. Clears the TM details cache first, so name/city changes are picked up.

## Result
Every TM + distribution has a report for the month. Unaudited ones show as **Non Compliant** with everyone **Not Audited**.

## Output
`{ distributions: <count> }`

## My notes
- 
