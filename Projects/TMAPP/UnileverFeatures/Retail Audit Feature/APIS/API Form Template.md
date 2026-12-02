# 📄 FILE: APIs/API Form Template.md

---
tags: [retail-audit, api, app]
method: GET
path: /safety-audit/form/{distributionCode}
---
# API Form Template

`GET /safety-audit/form/{distributionCode}`

Used by [[S4 Questions]].

## Returns
- Form `_id` → send as `surveyId`.
- Questions: `id`, `name`, `subQuestions`.
  - `dataType: radio` → the answer. `choices[]` have `label` + `_id`.
  - `dataType: image` → the photo slot. Its `_id` is the `subQuestionId` for [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/APIS/API Upload Photos]].

Current ids: [[Template IDs]].

## My notes
- 

