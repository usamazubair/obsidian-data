---
tags: [retail-audit, api, app-api, ai]
method: POST
path: /safety-audit/validate/photos
---
# POST Validate Licence

`POST /safety-audit/validate/photos` — `multipart/form-data`

**Purpose:** read the licence photo and return a `licenceToken` that submit needs. **Nothing is saved.** Call only when the licence answer is Yes or Learner.

## Body
| Field | | |
|---|---|---|
| files | required | exactly 1 photo |
| payrollName | required | text (or `resource.payrollName`) |
| responses | required | text, JSON array of radio answers (same shape as submit) |
| surveyId | optional | text; default = latest form |

## Logic
1. Role TM / SUPER_ADMIN. [[Who Can Audit]]
2. Not exactly one file → `"Send exactly one licence photo."`
3. `responses` missing → `"responses is required"`. Find the licence answer in it:
   - Yes → expect a **driving licence**
   - Learner → expect a **learner permit**
   - anything else → `"The driving_license answer must be Yes or Learner to validate a licence photo."`
   [[Licence Answer Rules]]
4. `payrollName` missing → `"payrollName is required"`.
5. `BYPASS_PHOTO_VALIDATION=true` → passes without reading. [[AI Settings]]
6. Read the text with EasyOCR. [[Licence Reading]]
7. Not a licence or permit → `"Photo does not appear to be a driving licence or learner permit…"`
8. Wrong card kind → `"This is a learner permit, but a driving licence was expected…"` (or the reverse).
9. Name check → `"Name does not match payroll name. Please re-enter."` [[Licence Name Rule]]
10. Expired → `"Licence is expired…"`; date unreadable → `"…expiry date could not be read clearly. Please retake…"` [[Licence Expiry Rule]]
11. Pass → sign a `licenceToken`. [[Licence Token]]

## Response
Pass:
```json
{ "isSuccessfull": true, "isLicence": true, "isLearner": false, "licenceType": "Licence",
  "nameMatch": true, "expired": false, "expiryDate": "2030-02-28", "licenceToken": "eyJ..." }
```
Fail (400): `message: "License validation failed: <reason>"` + the same flags, no token.

Next: [[POST Submit Audit]]

## My notes
- 
