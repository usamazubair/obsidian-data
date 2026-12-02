---
tags: [retail-audit, api, testing-api]
method: POST
path: /safety-audit/test/run-report
---
# POST Test Run Report

`POST /safety-audit/test/run-report` — admins: any report; a TM: only their own.

## Body
```json
{ "reportId": "6b0ed4415649f403f5a6ba5f", "ai": true }
```
`reportId` = `_id` of a `tmg-todo-audit-user-report`. `ai` default true.

## Logic
1. Find the user report → else `"Audit report not found"`.
2. TM and not theirs → `"This audit report belongs to another TM"`.
3. Find its submission → else `"The submission of this audit report no longer exists"`.
4. Re-run answers + AI photo checks ([[Build User Report]]), rewrite the report, rebuild the distribution ([[Rebuild Distribution Report]]).
5. Error → saved as `validationError` on the submission and returned.

## Response
`previousStatus`, `status`, `reasons`, `failedChecks`, `photoChecks`, `imagesCount`, `tookMs`, `aiChecks`.

Use it to debug one audit, e.g. read `photoChecks.motorcycle.detail` to see what the model saw.

## My notes
- 
