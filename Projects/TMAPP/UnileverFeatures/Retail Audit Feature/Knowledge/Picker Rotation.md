# 📄 FILE: Logic/Picker Rotation.md

---
tags: [retail-audit, logic]
---
# Picker Rotation

Decides who appears in [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Screens/S2 Pick Person]]. Same rule is enforced on [[API Submit]].

1. Take everyone on payroll for this TM + distribution.
2. Hide anyone already audited **this month**.
3. For the rest, count their audits in **earlier months** (this distribution).
4. **pending** = people with the lowest count.
5. **required** = min(5, people left).
6. If pending < required → **top up**: also show the others as `already_submitted`, so the TM can still reach the minimum.
7. Pending first, then already_submitted.

Example: 7 people, 4 never audited, 3 audited in November → 4 pending + 3 already_submitted in December.

Related: [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Knowledge/Audit Window]], [[Distribution Report]] (coverage uses the same min(5, N)).

## My notes
- 