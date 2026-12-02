---
tags: [retail-audit, data]
---
# Collections

| Collection | Written by | Holds |
|---|---|---|
| `tmg-user-payrol` | payroll import, [[POST Add Dummy Supervisors]] | people per distribution: `project: RETAIL_AUDIT`, `distributorCode`, `employee_code`, `full_name`, `designation`, `tm_emails` → [[Payroll Resources]] |
| `tmg-survey` | setup | the form (`type: retail-audit-form`) → [[Template IDs]] |
| `tmg-survey-submission` | [[POST Submit Audit]], [[POST Upload Photos]], crons | the raw audit; `isValidate`, `validationLockedAt`, `validationError`, `responses.status` |
| `tmg-todo-audit-user-report` | [[Build User Report]] | one per audit (unique `submissionId`) |
| `tmg-todo-audit-report` | [[Rebuild Distribution Report]] | one per TM + distribution + month (unique) |
| `tmg-user` | – | TM name, `areasAssigned` (distributor name, area, territory) |
| `tmg-user-hierarchy` | – | TM city, region, AM, GM, `isActive` |

## Indexes (made by the cron)
- audit report: `tenant + tm.email + distributorId + windowStartDate` (unique); `tenant + window + city`
- user report: `submissionId` (unique); `tenant + window + city`; `tenant + tm.email + distributorId + windowStartDate`
- submissions: `type + isValidate + submittedAt` (retail audit only)

## My notes
- 
