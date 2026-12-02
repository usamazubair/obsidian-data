---
tags: [retail-audit, business-logic]
---
# Licence Token

Links [[POST Validate Licence]] to [[POST Submit Audit]], so a submit can't skip the licence check.

- Returned only when the licence check passes.
- Signed with its **own secret** (can't be used as a login token).
- Valid **2 hours**.
- Holds: purpose, **TM email**, **payroll name**.

## On submit (licence Yes / Learner)
| Problem | Message |
|---|---|
| missing | "Licence must be validated via validate/photos before submitting." |
| expired | "Licence check has expired. Please validate the licence again." |
| bad / wrong purpose | "Licence check is invalid. Please validate the licence again." |
| other TM | "Licence was validated by a different user…" |
| other person | "Licence was validated for "X", not "Y"…" |

## My notes
- 
