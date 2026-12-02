---
tags: [retail-audit, business-logic]
---
# Distribution Compliance Rule

For one **TM + distribution + month**:

**Compliant** = coverage met = audited ≥ **min(5, people)**. [[Coverage Rule]]

- **Coverage only.** How many audited people passed or failed does **not** change it.
- Example: 20 people, 6 audited, 3 of them Non Compliant → **Compliant** (6 ≥ 5).
- Example: 3 people, 2 audited → **Non Compliant** (2 < 3).
- Nobody audited → Non Compliant (shows thanks to the [[Hourly Sweep Cron]]).

Built by [[Rebuild Distribution Report]]. Over several months: [[Dashboard Distribution Status]].

## My notes
- 
