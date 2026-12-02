# 📄 FILE: Screens/S4 Questions.md

---
tags: [retail-audit, screen]
step: 4
---
# S4 Questions

**What the TM sees:** 4 questions with an answer and a photo each, plus a full motorcycle photo.

**API:** [[API Form Template]] gives the questions and ids. Do not hard-code ids. Current ids: [[Template IDs]].

| Question | Answers | Photo |
|---|---|---|
| driving_license | Yes / No / Learner | Licence card |
| helmet | Yes / No | Helmet |
| side_mirrors | Yes / No | Side mirrors |
| indicators | Yes / No | Indicators with plate |
| motorcycle_picture | none | Full bike with plate |

## Logic
- Photos are taken here but uploaded **after** submit ([[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Screens/S7 Photo Upload]]).
- Licence **Yes** or **Learner** → go to [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Screens/S5 Licence Check]].
- Licence **No** → skip to [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Screens/S6 Bike Number and Submit]]. The audit will be Non Compliant ([[Answer Check]]).

## My notes
- 