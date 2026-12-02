---
tags: [retail-audit, api, app-api]
method: GET
path: /safety-audit/compliance
---
# GET Compliance Target

`GET /safety-audit/compliance?distributionCode=…`

**Purpose:** how many people in this distribution are Compliant this month, against a 50% target.

## Logic
1. `distributionCode` required.
2. `eligibleWorkforce` = Supervisors + DSRs on payroll. [[Payroll Resources]]
3. 0 people → `applicable: false`, `targetMet: null`.
4. `compliantCount` = distinct people with a **Compliant** audit this month in this distribution (status written back by the [[Process Submissions Cron]]).
5. `minimumCompliantRequired` = ceil(50% of workforce).
6. `actualCompliancePercent` = compliant ÷ workforce × 100.
7. `targetMet` = compliant ≥ minimum.

Different from coverage: [[Compliance Target Rule]] vs [[Coverage Rule]].

## My notes
- 
