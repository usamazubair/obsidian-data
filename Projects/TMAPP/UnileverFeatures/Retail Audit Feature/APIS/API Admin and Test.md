# 📄 FILE: APIs/API Admin and Test.md

---
tags: [retail-audit, api, admin]
---
# API Admin and Test

Not for the app.

| API | Who | What |
|---|---|---|
| `POST /safety-audit/reports/run` | Admin | Runs [[Claim Submission]] then [[Hourly Sweep]] now |
| `POST /safety-audit/test/run-tm` `{email, reprocess?, ai?}` | Admin | Whole cron for one TM, no 30-min wait |
| `POST /safety-audit/test/run-report` `{reportId, ai?}` | Admin, or TM for own | Re-runs one [[User Report]] |
| `POST/DELETE /safety-audit/test/dummy-supervisors` | Admin | Adds/removes test people |

`ai: true` runs the AI [[Photo Checks]] even if `BYPASS_PHOTO_VALIDATION=true`.
