---
tags: [retail-audit, api, app-api]
method: GET
path: /safety-audit/form/safety-audit-information
---
# GET Picker

`GET /safety-audit/form/safety-audit-information?distributionCode=50250213`
Also at `GET /survey/form/safety-audit-information` (same code).

**Purpose:** is the audit open this month, and who can the TM audit in this distribution.

## Params
| Param | | |
|---|---|---|
| distributionCode | required | distributor code |

## Logic
1. Role must be TM or SUPER_ADMIN, else 403. [[Who Can Audit]]
2. `distributionCode` missing → 400.
3. Window closed → 400 `"Safety audit window is closed for this period."` with `title: "Safety Audit Unavailable"`, `isOpen: false`. [[Audit Window]]
4. Load people from payroll. [[Payroll Resources]]
5. Build the lists with [[Picker Rotation]].
6. Coverage: `required = min(5, people)`, `auditedCount` = people audited this month, `coverageMet = auditedCount ≥ required`. [[Coverage Rule]]
7. No people at all → `required: 0`, `coverageMet: null`, `applicable: false`, `note`.

## Response
```json
{
  "isOpen": true, "startDate": "...", "endDate": "...",
  "distribution": "50250213",
  "required": 5, "auditedCount": 0, "coverageMet": false, "applicable": true,
  "cycle": { "topUp": true, "pendingCount": 4, "alreadySubmittedCount": 3 },
  "not_editable": "Fetched from payroll - not editable",
  "not_matches": "Name Not matches with payroll",
  "matches": "Name matches with payroll",
  "enter_name": "Enter Name ( as per payroll )",
  "already_submitted": "Already submitted",
  "options": [
    { "title": "Supervisor", "heading": "...", "desc": "...", "name_options": [] },
    { "title": "Dsr", "heading": "...", "desc": "...", "name_options": [
      { "resourceId": "19604113", "name": "Malik Qadeer", "payroll": "Malik Qadeer",
        "employeeCode": "19604113", "designation": "DSR", "routeCode": "BSTR03",
        "status": "pending", "label": null, "lastAuditedAt": null } ] }
  ]
}
```
The label texts live on the server so wording can change without an app release.

Next: [[GET Form Template]]

## My notes
- 
