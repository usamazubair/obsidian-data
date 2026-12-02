---
tags: [retail-audit, api, dashboard-api]
method: GET
path: /safety-audit/dashboard/user-report/:id
---
# GET Dashboard User Report

`GET /safety-audit/dashboard/user-report/{id}` — one audit in full.

## Logic
1. `id` must be a valid ObjectId → else 400 `"Invalid report id"`.
2. Same role scope as the other dashboard APIs ([[Dashboard Scope and Filters]]).
3. Not found → 404 `"Audit report not found"`.

## Returns `report`
From `tmg-todo-audit-user-report` ([[Build User Report]]):
- `resource`: resourceId, name, role, payrollName, bikeNumber
- `tm`, `am`, `gm`, `city`, `region`, `distributorId`, `distributorName`, `area`, `territory`
- `questions[]`: question, answer, photos
- `photoChecks`: motorcycle, numberPlate, sideMirrors, indicators — each `status`, `score`, `message` (+ `plate`, `detectedText`, `expectedBikeNumber`, `detail`) → [[Photo Check Chain]]
- `status`, `reasons`, `failedChecks`, `imagesCount`, `conductedAt`, `validatedAt`, `auditReportId`

Re-run it: [[POST Test Run Report]].

## My notes
- 
