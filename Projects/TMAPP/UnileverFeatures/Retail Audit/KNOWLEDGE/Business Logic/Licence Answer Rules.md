---
tags: [retail-audit, business-logic]
---
# Licence Answer Rules

The `driving_license` question has 3 answers.

| Answer | Photo check in app | Token on submit | Cron |
|---|---|---|---|
| **Yes** | [[POST Validate Licence]] must find a **driving licence** | required | passes |
| **Learner** | must find a **learner permit** | required | passes |
| **No** | none | not needed | **Non Compliant** ("driving_license: No") |

- Uploading the other card (licence when Learner was chosen, or the reverse) is rejected.
- The answer is read from `responses` by matching `radio_value` to the form's choice ids. [[Template IDs]]

## My notes
- 
