---
tags: [retail-audit, api, app-api]
method: POST
path: /safety-audit/submit
---
# POST Submit Audit

`POST /safety-audit/submit` — JSON. Answers only, no photos.

**Purpose:** save one audit for one person. The result is worked out later by the [[Process Submissions Cron]].

## Body
```json
{
  "distributorId": "18001737",
  "surveyId": "6af455756f200673bae1e267",
  "conductedAt": "2026-12-02T10:00:00.000Z",
  "resourceBikeNumber": "LEF287",
  "licenceToken": "eyJ...",
  "resource": { "resourceId": "19604113", "name": "Malik Qadeer", "role": "Dsr",
                "payrollName": "Malik Qadeer", "enteredName": "Malik Qadeer" },
  "responses": [
    { "_id": "6af455716f200673bae1e24b", "dataType": "radio",
      "parentId": "1762800001001", "parentName": "driving_license",
      "radio_value": "6af455716f200673bae1e248" }
  ]
}
```
| Field | | |
|---|---|---|
| distributorId | required | |
| resourceBikeNumber | required | 3–15 letters/digits/space/dash, saved upper case. [[Bike Number Rule]] |
| resource | required | from the picker item; `role` = `Supervisor` or `Dsr` |
| responses | required | one radio answer per question; `parentName` wins over `parentId` |
| licenceToken | if licence Yes/Learner | from [[POST Validate Licence]] |
| surveyId | optional | default latest form |
| conductedAt | optional | default now |

## Checks, in order (any fail = 400)
1. Role TM / SUPER_ADMIN. [[Who Can Audit]]
2. Body is JSON.
3. `resourceBikeNumber` present and valid.
4. `distributorId`, `resource`, `responses` present.
5. Form found.
6. Licence answer present.
7. Licence Yes/Learner → token present, not expired (2 h), same TM, same payroll name. [[Licence Token]]
8. Every Yes/No question answered with a valid choice.
9. Window still open. [[Audit Window]]
10. Typed name = payroll name. [[Typed Name Match]]
11. Person not audited already this month in this distribution. [[One Audit Per Person Per Month]]
12. Person on payroll for this TM + distribution, same role, same payroll name. [[Payroll Resources]]
13. Person allowed by [[Picker Rotation]] → else `"This resource was already audited in the current cycle. Please audit a pending resource."`

## Saves
`tmg-survey-submission`: `type: retail-audit-form`, `userEmail` = the TM, `distributorId`, `conductedAt`, `isValidate: false`, and `responses`:
- `resource` (+ `employeeCode`, `designation`, `routeCode`, `nameMatch`, `bikeNumber`)
- `questions[]`: `questionId, name, question, label, kind, answer, attachments: []`
- `auditPeriod: {startDate, endDate}`

## Response
`submissionId`, `questions`, `required`, `auditedCount`, `coverageMet`, `cycle`, `options` — the picker **after** this audit (same shape as [[GET Picker]]).

Next: [[POST Upload Photos]]

## My notes
- 
