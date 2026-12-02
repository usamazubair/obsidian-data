---
tags: [retail-audit, business-logic, dashboard]
---
# Dashboard Person Status

One person (distribution + resource) over the chosen period:

- **Not Audited** — no audits in the period.
- **Compliant** — pass rate **≥ 80%** (Compliant audits ÷ audits).
- **Non Compliant** — below 80%.

With one month selected a person has at most one audit, so it equals that audit's result ([[Audit Result Rule]]).

`usersCompliantPercent` = Compliant ÷ (Compliant + Non Compliant) — Not Audited are left out.

Used by [[GET Dashboard Users]], [[GET Dashboard Hierarchy]], [[GET Dashboard Stats]].

## My notes
- 
