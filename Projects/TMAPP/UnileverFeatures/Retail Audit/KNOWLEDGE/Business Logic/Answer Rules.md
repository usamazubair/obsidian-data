---
tags: [retail-audit, business-logic]
---
# Answer Rules

First check in [[Build User Report]].

- Every Yes/No question (helmet, side mirrors, indicators) must be **Yes**.
- `driving_license` must be **Yes** or **Learner**. [[Licence Answer Rules]]
- Anything else (No, missing) → reason `"<question>: No"` + that question in `failedChecks`.
- **Any** failed answer → photos are **not checked**, audit is Non Compliant.
- Every question in the form counts — no hard-coded ids.

## My notes
- 
