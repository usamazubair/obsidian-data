# 📄 FILE: Logic/Submit Checks.md

---
tags: [retail-audit, logic]
---
# Submit Checks

Everything [[API Submit]] checks, in order. Any failure = 400 with `message`.

1. Body is valid JSON.
2. `resourceBikeNumber` present and 3–15 letters/digits.
3. `distributorId`, `resource`, `responses` present.
4. Form found (`surveyId` or latest retail audit form).
5. Licence answer present.
6. Licence Yes/Learner → valid `licenceToken` ([[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Knowledge/Licence Validation]]): not expired, same TM, same payroll name.
7. Every Yes/No question answered.
8. [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Knowledge/Audit Window]] still open.
9. [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Knowledge/Entered Name Match]].
10. Not audited already this month in this distribution.
11. Person is on payroll for this TM + distribution, with the same role and payroll name.
12. Person is allowed by [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Knowledge/Picker Rotation]].

Then the submission is saved with `isValidate: false` for the [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Report Cron]].

## My notes
- 