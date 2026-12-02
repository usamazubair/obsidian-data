# 📄 FILE: APIs/API Compliance.md

---
tags: [retail-audit, api, app]
method: GET
path: /safety-audit/compliance
---
# API Compliance

`GET /safety-audit/compliance?distributionCode=…` (optional for the app)

## Returns
- `eligibleWorkforce` – people on payroll
- `compliantCount` – Compliant audits this month (from the cron result on the submission)
- `minimumCompliantRequired` – half the workforce, rounded up
- `actualCompliancePercent`, `targetMet`, `applicable`

Status comes from [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Report Cron]] writing `responses.status` back to the submission.

## My notes
- 