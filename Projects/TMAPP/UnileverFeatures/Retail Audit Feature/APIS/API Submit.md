# 📄 FILE: APIs/API Submit.md

---
tags: [retail-audit, api, app]
method: POST
path: /safety-audit/submit
---
# API Submit

`POST /safety-audit/submit` (JSON)

Used by [[S6 Bike Number and Submit]]. Checks: [[Submit Checks]].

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
    { "_id": "<radio subQuestion _id>", "dataType": "radio",
      "parentId": "<question id>", "parentName": "driving_license",
      "radio_value": "<choice _id>" }
  ]
}
```

## Returns
`submissionId`, `required`, `auditedCount`, `coverageMet`, `cycle`, `options` (same as [[API Picker]]).

Saved to `tmg-survey-submission` with `isValidate: false` → picked up by [[Claim Submission]].

## My notes
- 