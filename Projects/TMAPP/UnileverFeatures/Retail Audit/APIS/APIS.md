---
tags: [retail-audit, index]
---
# APIS

All need `Authorization: Bearer <token>`. Base: `{{server-url}}`. Every response has `message` and `isSuccessfull`. Errors are 400 (403 for wrong role, 404 not found).

## App APIS (iOS / Android), in call order
1. [[GET Picker]]
2. [[GET Form Template]]
3. [[POST Validate Licence]] (only if licence answer is Yes or Learner)
4. [[POST Submit Audit]]
5. [[POST Upload Photos]]
6. [[GET Compliance Target]] (optional)

## Dashboard APIS (web)
- [[GET Dashboard Stats]]
- [[GET Dashboard Summary]]
- [[GET Dashboard Hierarchy]]
- [[GET Dashboard Month-wise]]
- [[GET Dashboard Distributions]]
- [[GET Dashboard Users]]
- [[GET Dashboard User Report]]

Shared rules: [[Dashboard Scope and Filters]].

## Testing APIS
- [[POST Run Reports Now]]
- [[POST Test Run TM]]
- [[POST Test Run Report]]
- [[POST Add Dummy Supervisors]]
- [[DELETE Remove Dummy Supervisors]]

## My notes
- 
