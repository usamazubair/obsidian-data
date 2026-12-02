# 📄 FILE: APIs/API Picker.md

---
tags: [retail-audit, api, app]
method: GET
path: /safety-audit/form/safety-audit-information
---
# API Picker

`GET /safety-audit/form/safety-audit-information?distributionCode=50250213`

Used by [[S1 Select Distribution]] and [[S2 Pick Person]].

## Returns
- `isOpen`, `startDate`, `endDate` → [[Audit Window]]
- `required`, `auditedCount`, `coverageMet`
- `cycle: {topUp, pendingCount, alreadySubmittedCount}` → [[Picker Rotation]]
- Label texts: `matches`, `not_matches`, `enter_name`, `already_submitted`, …
- `options[]`: `{title: "Supervisor"|"Dsr", name_options[]}`
  - each: `resourceId, name, payroll, employeeCode, designation, routeCode, status, label, lastAuditedAt`

## My notes
- 
