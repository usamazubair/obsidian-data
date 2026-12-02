# 📄 FILE: Screens/S3 Enter Name.md

---
tags: [retail-audit, screen]
step: 3
---
# S3 Enter Name

**What the TM sees:** a text box. They type the person's name.

## Logic
- The app compares it with `payroll` from the picked item. See [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Knowledge/Entered Name Match]].
- Match → show the `matches` text and continue.
- No match → show `not_matches` and stay.
- The server checks it again on submit ([[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Knowledge/Submit Checks]]).

**Next:** [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Screens/S4 Questions]]

## My notes
- 