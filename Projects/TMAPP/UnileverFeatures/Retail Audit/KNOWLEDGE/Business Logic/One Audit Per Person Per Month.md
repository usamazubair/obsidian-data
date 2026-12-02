---
tags: [retail-audit, business-logic]
---
# One Audit Per Person Per Month

- A person can be audited **once per month per distribution**.
- [[POST Submit Audit]] rejects a second one: `"This resource has already been audited in this period."` (+ the existing `submissionId`).
- [[GET Picker]] hides anyone already audited this month.
- Next month they come back according to [[Picker Rotation]].

## My notes
- 
