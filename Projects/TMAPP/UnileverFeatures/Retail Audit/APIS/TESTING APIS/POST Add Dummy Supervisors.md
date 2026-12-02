---
tags: [retail-audit, api, testing-api]
method: POST
path: /safety-audit/test/dummy-supervisors
---
# POST Add Dummy Supervisors

`POST /safety-audit/test/dummy-supervisors` — **ADMIN / SUPER_ADMIN only**.

## Body
```json
{ "email": "tm@unilever.com", "distributorCode": "50250213" }
```
`distributorCode` optional: default = the TM's first payroll distribution.

## Logic
- Adds (or refreshes) **5 Supervisors** named `MUHAMMAD USAMA ZUBAIR` to `tmg-user-payrol`.
- Codes: `DUMMY-<distributorCode>-1` … `-5`, routes `DUMMY-SPV-1…5`.
- Copies hierarchy, city, region, distributor name from a real payroll row of the same TM + distribution, so reports look normal.
- Marked `isDummy: true`.
- Lets you test the whole flow without touching real people.

Remove with [[DELETE Remove Dummy Supervisors]].

## My notes
- 
