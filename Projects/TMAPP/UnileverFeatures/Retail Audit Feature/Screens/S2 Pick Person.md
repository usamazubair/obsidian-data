# 📄 FILE: Screens/S2 Pick Person.md

---
tags: [retail-audit, screen]
step: 2
---
# S2 Pick Person

**What the TM sees:** two lists, Supervisors and DSRs (`options[0]` and `options[1]` from [[API Picker]]).

## Logic
- Each item is one person from payroll ([[Collections]] → `tmg-user-payrol`).
- `status: pending` = still to audit. Pending people come first.
- `status: already_submitted` = audited in an earlier month. Shown only when there are not enough pending people to reach the minimum. Show its `label`.
- Anyone audited **this month** is hidden.
- Full rule: [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Knowledge/Picker Rotation]].

**Next:** [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Screens/S3 Enter Name]]

## My notes
- 