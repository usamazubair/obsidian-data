---
tags: [retail-audit, api, testing-api]
method: DELETE
path: /safety-audit/test/dummy-supervisors
---
# DELETE Remove Dummy Supervisors

`DELETE /safety-audit/test/dummy-supervisors?email=tm@unilever.com` — **ADMIN / SUPER_ADMIN only**. No `email` = remove **all** dummies.

## Logic
1. Finds payroll rows with `isDummy: true` (for that TM).
2. Deletes them, their submissions and their user reports.
3. Rebuilds the affected distribution reports for the current month ([[Rebuild Distribution Report]]).

## Response
`employeeCodes`, `pairs`, and counts: `payroll`, `submissions`, `userReports`.

Note: only payroll rows with `isDummy: true` are removed (the ones [[POST Add Dummy Supervisors]] creates). Any other test rows have to be removed by hand.

## My notes
- 
