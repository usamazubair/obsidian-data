# 📄 FILE: Screens/S5 Licence Check.md

---
tags: [retail-audit, screen]
step: 5
---
# S5 Licence Check

**When:** only if driving_license is Yes or Learner.

**API:** [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/APIS/API Validate Licence]]. Sends the licence photo, `payrollName` and `responses`.

## Logic
- Server reads the card and decides pass or fail. Full rule: [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Knowledge/Licence Validation]].
- Pass → returns `licenceToken`. Keep it for submit.
- Fail → 400 with `message`. Show it and let the TM retake the photo.
- Nothing is saved here.

**Next:** [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Screens/S6 Bike Number and Submit]]

## My notes
- 
