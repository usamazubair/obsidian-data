---
tags: [retail-audit, business-logic]
---
# Audit Result Rule

One audit (one person, one month):

**Compliant** = every answer passes ([[Answer Rules]]) **and** every photo check passes ([[Photo Check Chain]]).
Otherwise **Non Compliant**, with:
- `reasons` — readable messages, e.g. "helmet: No", "Number plate not visible in the motorcycle photo"
- `failedChecks` — short names, e.g. `Helmet`, `Number Plate`; counted in [[GET Dashboard Summary]]

A photo check that was **not tested** (an earlier gate failed) or **bypassed** is not a reason.

Saved on the user report and written back to the submission (`responses.status`, `responses.reasons`).

## My notes
- 
