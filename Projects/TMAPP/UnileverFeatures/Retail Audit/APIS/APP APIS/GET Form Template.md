---
tags: [retail-audit, api, app-api]
method: GET
path: /safety-audit/form/{distributionCode}
---
# GET Form Template

`GET /safety-audit/form/{distributionCode}`
Also at `GET /survey/form/{dist_id}?type=retail-audit-form`.

**Purpose:** the questions the app shows.

## Logic
1. Role must be TM or SUPER_ADMIN. [[Who Can Audit]]
2. Returns the **latest** `tmg-survey` with `type: retail-audit-form`. The distribution code is not used (same form for everyone).
3. None found → 404 `"No retail audit form found"`.

## Response
- `_id` → send as `surveyId` on [[POST Validate Licence]] and [[POST Submit Audit]].
- `questions[]`: `id`, `name`, `subQuestions[]`
  - `dataType: "radio"` → the answer; `choices[]` = `{label, _id}` (Yes / No / Learner)
  - `dataType: "image"` → the photo slot; its `_id` = `subQuestionId` for [[POST Upload Photos]]

Current ids: [[Template IDs]].

## My notes
- 
