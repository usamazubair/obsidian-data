---
tags: [retail-audit, business-logic]
---
# Picker Rotation

Decides who the TM can pick in [[GET Picker]]. [[POST Submit Audit]] uses the **same** state, so the two never disagree.

## Rule
1. Start with everyone on payroll for this TM + distribution. [[Payroll Resources]]
2. For each, count audits in this distribution **before** this month.
3. `minCount` = the lowest count.
4. **pending** = people whose count = minCount.
5. `required` = min(5, people).
6. **Top up**: if pending < required, also show everyone else as **already_submitted** (label "Already submitted").
7. Anyone audited **this month** is hidden.
8. Pending first, then already_submitted.

## Example
7 people, 4 never audited, 3 audited in November →
December: 4 pending + 3 already_submitted. The TM audits any 5.

## Notes
- Counts use **earlier months only**, so finishing everyone mid-month doesn't bring the full list back until next month.
- An already_submitted person stays listed until audited this month or the month ends.

Related: [[Coverage Rule]].

## My notes
- 
