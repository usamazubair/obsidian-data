---
tags: [retail-audit, business-logic]
---
# Coverage Rule

Each month, per **TM + distribution**:

- `required` = **min(5, people on payroll)**
- `auditedCount` = people audited this month (pending or already submitted)
- `coverageMet` = auditedCount ≥ required

| People | Required |
|---|---|
| 12 | 5 |
| 5 | 5 |
| 3 | 3 |
| 0 | not applicable |

Shown live in [[GET Picker]] and [[POST Submit Audit]]. Decides the distribution status: [[Distribution Compliance Rule]].

## My notes
- 
