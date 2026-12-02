---
tags: [retail-audit, business-logic]
---
# Compliance Target Rule

A **different** number from coverage, used by [[GET Compliance Target]].

- Question: of the **whole** workforce, are at least **50%** Compliant this month?
- `minimumCompliantRequired` = ceil(50% × people on payroll)
- `compliantCount` = distinct people with a Compliant audit this month
- Example: 10 people, 5 audited, 3 Compliant → 30%, target 5 → **not met** (even though coverage is met).

| | Coverage | Compliance target |
|---|---|---|
| Asks | did enough people get audited? | did enough people pass? |
| Base | min(5, N) | 50% of N |
| Decides distribution status | yes | no |

## My notes
- 
