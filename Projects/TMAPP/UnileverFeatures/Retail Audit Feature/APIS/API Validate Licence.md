# 📄 FILE: APIs/API Validate Licence.md

---
tags: [retail-audit, api, app]
method: POST
path: /safety-audit/validate/photos
---
# API Validate Licence

`POST /safety-audit/validate/photos` (multipart)

Used by [[S5 Licence Check]]. Rules: [[Licence Validation]].

## Body
| Field | | |
|---|---|---|
| files | required | exactly 1 licence photo |
| payrollName | required | text |
| responses | required | text, JSON array of radio answers |
| surveyId | optional | text |

## Returns
- Pass: `isLicence, isLearner, licenceType, nameMatch, expired, expiryDate, licenceToken`
- Fail (400): `message` + the same flags.

## My notes
- 
