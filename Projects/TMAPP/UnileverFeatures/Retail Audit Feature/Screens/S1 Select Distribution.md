# 📄 FILE: Screens/S1 Select Distribution.md

---
tags: [retail-audit, screen]
step: 1
---
# S1 Select Distribution

**What the TM sees:** their distributions. They tap one to start.

**API:** [[API Picker]] with `distributionCode`.

## Logic
- If `isOpen` is false, the audit is blocked. See [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Knowledge/Audit Window]].
- Show `required` (audits needed this month) and `auditedCount` (done so far).
- `coverageMet: true` means this distribution already has enough audits this month.

**Next:** [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Screens/S2 Pick Person]]

## My notes
- 