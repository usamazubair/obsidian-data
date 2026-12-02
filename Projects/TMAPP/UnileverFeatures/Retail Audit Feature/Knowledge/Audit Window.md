# 📄 FILE: Logic/Audit Window.md

---
tags: [retail-audit, logic]
---
# Audit Window

- One calendar month, Pakistan time (UTC+5).
- 1st 00:00 to last day 23:59:59.
- Next month opens automatically. Nothing to configure.
- Stored as UTC, e.g. December 2026 = `2026-11-30T19:00Z` → `2026-12-31T18:59:59.999Z`.

Used by: [[API Picker]], [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Knowledge/Submit Checks]] (window re-checked on submit), [[Hourly Sweep]], [[Distribution Report]].

## My notes
- 