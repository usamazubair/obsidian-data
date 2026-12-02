# 📄 FILE: Screens/S6 Bike Number and Submit.md

---
tags: [retail-audit, screen]
step: 6
---
# S6 Bike Number and Submit

**What the TM sees:** a bike number box (e.g. `LEF287`) and a Submit button.

**API:** [[API Submit]].

## Logic
- `resourceBikeNumber` is required: 3–15 letters, digits, spaces or dashes. Saved upper case.
- The cron later checks the number plate in the motorcycle photo against it ([[Number Plate Check]]).
- The server runs all of [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Knowledge/Submit Checks]] before saving.
- Success returns `submissionId` and a fresh picker. Replace the lists from [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Screens/S2 Pick Person]] with it.

**Next:** [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Screens/S7 Photo Upload]]

## My notes
- 