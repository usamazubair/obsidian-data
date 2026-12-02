---
tags: [retail-audit, business-logic]
---
# Audit Window

- One **calendar month**, Pakistan time (UTC+5, no daylight saving).
- 1st 00:00 → last day 23:59:59.999.
- The next month opens **automatically**. Nothing to configure.
- Stored in UTC: December 2026 = `2026-11-30T19:00:00Z` → `2026-12-31T18:59:59.999Z`.
- An audit belongs to the month of its `conductedAt`.

Used in: [[GET Picker]] (closed → 400), [[POST Submit Audit]] (re-checked, it can close between opening the form and submitting), [[Picker Rotation]], [[Rebuild Distribution Report]], [[Hourly Sweep Cron]].

## My notes
- 
