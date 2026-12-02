

---

# 📄 FILE: Retail Audit.md

---
tags: [retail-audit, home]
---
# Retail Audit

The TM audits the bike safety of their Supervisors and DSRs once a month. The app collects answers and photos. Every 5 minutes a cron checks them and builds the reports. The web dashboard reads those reports.

Open **Graph view** to see every note linked, or open [[Retail Audit Flow.canvas|Retail Audit Flow]] to see the whole feature on one board.

## App screens (in order)
1. [[S1 Select Distribution]]
2. [[S2 Pick Person]]
3. [[S3 Enter Name]]
4. [[S4 Questions]]
5. [[S5 Licence Check]]
6. [[S6 Bike Number and Submit]]
7. [[S7 Photo Upload]]
8. [[S8 Result]]

## Backend
- Cron: [[Report Cron]]
- Dashboard: [[Dashboard]]
- Rules: [[Audit Window]], [[Picker Rotation]], [[Entered Name Match]], [[Licence Validation]], [[Submit Checks]]
- Data: [[Collections]], [[Template IDs]]
- APIs: [[API Picker]], [[API Form Template]], [[API Validate Licence]], [[API Submit]], [[API Upload Photos]], [[API Compliance]], [[API Admin and Test]]

## Whole flow
```mermaid
flowchart LR
  S1[S1 Select distribution] --> S2[S2 Pick person]
  S2 --> S3[S3 Enter name]
  S3 --> S4[S4 Questions + photos]
  S4 -->|Licence Yes / Learner| S5[S5 Licence check]
  S4 -->|Licence No| S6
  S5 --> S6[S6 Bike number + submit]
  S6 --> S7[S7 Upload 5 photos]
  S7 --> C[Report cron, every 5 min]
  C --> UR[(user report)]
  C --> DR[(distribution report)]
  H[Hourly sweep] --> DR
  UR --> D[Web dashboard]
  DR --> D
```

## My notes
- 


---

# 📄 FILE: Screens/S1 Select Distribution.md

---
tags: [retail-audit, screen]
step: 1
---
# S1 Select Distribution

**What the TM sees:** their distributions. They tap one to start.

**API:** [[API Picker]] with `distributionCode`.

## Logic
- If `isOpen` is false, the audit is blocked. See [[Audit Window]].
- Show `required` (audits needed this month) and `auditedCount` (done so far).
- `coverageMet: true` means this distribution already has enough audits this month.

**Next:** [[S2 Pick Person]]

## My notes
- 


---

# 📄 FILE: Screens/S2 Pick Person.md

---
tags: [retail-audit, screen]
step: 2
---
# S2 Pick Person

**What the TM sees:** two lists, Supervisors and DSRs (`options[0]` and `options[1]` from [[API Picker]]).

## Logic
- Each item is one person from payroll ([[Collections]] → `tmg-user-payrol`).
- `status: pending` = still to audit. Pending people come first.
- `status: already_submitted` = audited in an earlier month. Shown only when there are not enough pending people to reach the minimum. Show its `label`.
- Anyone audited **this month** is hidden.
- Full rule: [[Picker Rotation]].

**Next:** [[S3 Enter Name]]

## My notes
- 


---

# 📄 FILE: Screens/S3 Enter Name.md

---
tags: [retail-audit, screen]
step: 3
---
# S3 Enter Name

**What the TM sees:** a text box. They type the person's name.

## Logic
- The app compares it with `payroll` from the picked item. See [[Entered Name Match]].
- Match → show the `matches` text and continue.
- No match → show `not_matches` and stay.
- The server checks it again on submit ([[Submit Checks]]).

**Next:** [[S4 Questions]]

## My notes
- 


---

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
- Photos are taken here but uploaded **after** submit ([[S7 Photo Upload]]).
- Licence **Yes** or **Learner** → go to [[S5 Licence Check]].
- Licence **No** → skip to [[S6 Bike Number and Submit]]. The audit will be Non Compliant ([[Answer Check]]).

## My notes
- 


---

# 📄 FILE: Screens/S5 Licence Check.md

---
tags: [retail-audit, screen]
step: 5
---
# S5 Licence Check

**When:** only if driving_license is Yes or Learner.

**API:** [[API Validate Licence]]. Sends the licence photo, `payrollName` and `responses`.

## Logic
- Server reads the card and decides pass or fail. Full rule: [[Licence Validation]].
- Pass → returns `licenceToken`. Keep it for submit.
- Fail → 400 with `message`. Show it and let the TM retake the photo.
- Nothing is saved here.

**Next:** [[S6 Bike Number and Submit]]

## My notes
- 


---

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
- The server runs all of [[Submit Checks]] before saving.
- Success returns `submissionId` and a fresh picker. Replace the lists from [[S2 Pick Person]] with it.

**Next:** [[S7 Photo Upload]]

## My notes
- 


---

# 📄 FILE: Screens/S7 Photo Upload.md

---
tags: [retail-audit, screen]
step: 7
---
# S7 Photo Upload

**When:** right after submit.

**API:** [[API Upload Photos]]. All 5 photos in one call.

## Logic
- Each file is paired with `{questionId, subQuestionId}` in the same order.
- Server replies at once and stores to S3 in the background.
- A slot that already has a photo is skipped, so a failed upload can be sent again.
- The cron waits until every question has a photo, or 30 minutes ([[Claim Submission]]).

**Next:** [[S8 Result]]

## My notes
- 


---

# 📄 FILE: Screens/S8 Result.md

---
tags: [retail-audit, screen]
step: 8
---
# S8 Result

**No app call.** The result is computed later by the [[Report Cron]].

## Logic
- Compliant = every answer is Yes (licence may be Learner) and every photo check passed.
- Result shows on the web [[Dashboard]] and in [[User Report]].
- The distribution counts toward coverage as soon as the audit is submitted ([[Distribution Report]]).

## My notes
- 


---

# 📄 FILE: Logic/Audit Window.md

---
tags: [retail-audit, logic]
---
# Audit Window

- One calendar month, Pakistan time (UTC+5).
- 1st 00:00 to last day 23:59:59.
- Next month opens automatically. Nothing to configure.
- Stored as UTC, e.g. December 2026 = `2026-11-30T19:00Z` → `2026-12-31T18:59:59.999Z`.

Used by: [[API Picker]], [[Submit Checks]] (window re-checked on submit), [[Hourly Sweep]], [[Distribution Report]].

## My notes
- 


---

# 📄 FILE: Logic/Entered Name Match.md

---
tags: [retail-audit, logic]
---
# Entered Name Match

The name the TM types ([[S3 Enter Name]]) must equal the payroll name.

- Case and spaces are ignored.
- Checked in the app and again in [[Submit Checks]].
- Error: "Name does not match payroll name. Please re-enter."

Not the same as the licence name rule. That one is looser: [[Licence Validation]].

## My notes
- 


---

# 📄 FILE: Logic/Licence Validation.md

---
tags: [retail-audit, logic]
---
# Licence Validation

Runs in [[API Validate Licence]]. OCR = EasyOCR (local server, port 5055).

## Order
1. **Card kind.** Read from the photo. Must match the answer in `responses`: Yes = driving licence, Learner = learner permit. Wrong kind → error.
2. **Name.** Every word of the payroll name must be on the card.
   - A word matches if a card word shares at least half its letters in a row (min 2).
   - 1-letter words must appear exactly.
   - Extra words on the card are fine.
   - Payroll `Mubeen Ashraf`, card `Muhammad Mubeen Ashraf` → pass.
   - Payroll `Muhammad Aqib`, card `Muhammad Aqi Sae` → pass (Aqi has 3 of 4).
3. **Expiry.** Must not be expired.
   - Learner with no expiry date: issue date + 6 months (Punjab, KPK, Balochistan) or + 1 year (Sindh).
   - Date unreadable → asks to retake.

## Token
- Pass returns `licenceToken`, valid **2 hours**.
- Tied to this TM and this payroll name. [[Submit Checks]] rejects it for anyone else.

## My notes
- 


---

# 📄 FILE: Logic/Picker Rotation.md

---
tags: [retail-audit, logic]
---
# Picker Rotation

Decides who appears in [[S2 Pick Person]]. Same rule is enforced on [[API Submit]].

1. Take everyone on payroll for this TM + distribution.
2. Hide anyone already audited **this month**.
3. For the rest, count their audits in **earlier months** (this distribution).
4. **pending** = people with the lowest count.
5. **required** = min(5, people left).
6. If pending < required → **top up**: also show the others as `already_submitted`, so the TM can still reach the minimum.
7. Pending first, then already_submitted.

Example: 7 people, 4 never audited, 3 audited in November → 4 pending + 3 already_submitted in December.

Related: [[Audit Window]], [[Distribution Report]] (coverage uses the same min(5, N)).

## My notes
- 


---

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
6. Licence Yes/Learner → valid `licenceToken` ([[Licence Validation]]): not expired, same TM, same payroll name.
7. Every Yes/No question answered.
8. [[Audit Window]] still open.
9. [[Entered Name Match]].
10. Not audited already this month in this distribution.
11. Person is on payroll for this TM + distribution, with the same role and payroll name.
12. Person is allowed by [[Picker Rotation]].

Then the submission is saved with `isValidate: false` for the [[Report Cron]].

## My notes
- 


---

# 📄 FILE: APIs/API Admin and Test.md

---
tags: [retail-audit, api, admin]
---
# API Admin and Test

Not for the app.

| API | Who | What |
|---|---|---|
| `POST /safety-audit/reports/run` | Admin | Runs [[Claim Submission]] then [[Hourly Sweep]] now |
| `POST /safety-audit/test/run-tm` `{email, reprocess?, ai?}` | Admin | Whole cron for one TM, no 30-min wait |
| `POST /safety-audit/test/run-report` `{reportId, ai?}` | Admin, or TM for own | Re-runs one [[User Report]] |
| `POST/DELETE /safety-audit/test/dummy-supervisors` | Admin | Adds/removes test people |

`ai: true` runs the AI [[Photo Checks]] even if `BYPASS_PHOTO_VALIDATION=true`.

## My notes
- 


---

# 📄 FILE: APIs/API Compliance.md

---
tags: [retail-audit, api, app]
method: GET
path: /safety-audit/compliance
---
# API Compliance

`GET /safety-audit/compliance?distributionCode=…` (optional for the app)

## Returns
- `eligibleWorkforce` – people on payroll
- `compliantCount` – Compliant audits this month (from the cron result on the submission)
- `minimumCompliantRequired` – half the workforce, rounded up
- `actualCompliancePercent`, `targetMet`, `applicable`

Status comes from [[Report Cron]] writing `responses.status` back to the submission.

## My notes
- 


---

# 📄 FILE: APIs/API Form Template.md

---
tags: [retail-audit, api, app]
method: GET
path: /safety-audit/form/{distributionCode}
---
# API Form Template

`GET /safety-audit/form/{distributionCode}`

Used by [[S4 Questions]].

## Returns
- Form `_id` → send as `surveyId`.
- Questions: `id`, `name`, `subQuestions`.
  - `dataType: radio` → the answer. `choices[]` have `label` + `_id`.
  - `dataType: image` → the photo slot. Its `_id` is the `subQuestionId` for [[API Upload Photos]].

Current ids: [[Template IDs]].

## My notes
- 


---

# 📄 FILE: APIs/API Picker.md

---
tags: [retail-audit, api, app]
method: GET
path: /safety-audit/form/safety-audit-information
---
# API Picker

`GET /safety-audit/form/safety-audit-information?distributionCode=50250213`

Used by [[S1 Select Distribution]] and [[S2 Pick Person]].

## Returns
- `isOpen`, `startDate`, `endDate` → [[Audit Window]]
- `required`, `auditedCount`, `coverageMet`
- `cycle: {topUp, pendingCount, alreadySubmittedCount}` → [[Picker Rotation]]
- Label texts: `matches`, `not_matches`, `enter_name`, `already_submitted`, …
- `options[]`: `{title: "Supervisor"|"Dsr", name_options[]}`
  - each: `resourceId, name, payroll, employeeCode, designation, routeCode, status, label, lastAuditedAt`

## My notes
- 


---

# 📄 FILE: APIs/API Submit.md

---
tags: [retail-audit, api, app]
method: POST
path: /safety-audit/submit
---
# API Submit

`POST /safety-audit/submit` (JSON)

Used by [[S6 Bike Number and Submit]]. Checks: [[Submit Checks]].

## Body
```json
{
  "distributorId": "18001737",
  "surveyId": "6af455756f200673bae1e267",
  "conductedAt": "2026-12-02T10:00:00.000Z",
  "resourceBikeNumber": "LEF287",
  "licenceToken": "eyJ...",
  "resource": { "resourceId": "19604113", "name": "Malik Qadeer", "role": "Dsr",
                "payrollName": "Malik Qadeer", "enteredName": "Malik Qadeer" },
  "responses": [
    { "_id": "<radio subQuestion _id>", "dataType": "radio",
      "parentId": "<question id>", "parentName": "driving_license",
      "radio_value": "<choice _id>" }
  ]
}
```

## Returns
`submissionId`, `required`, `auditedCount`, `coverageMet`, `cycle`, `options` (same as [[API Picker]]).

Saved to `tmg-survey-submission` with `isValidate: false` → picked up by [[Claim Submission]].

## My notes
- 


---

# 📄 FILE: APIs/API Upload Photos.md

---
tags: [retail-audit, api, app]
method: POST
path: /survey/upload-form-images
---
# API Upload Photos

`POST /survey/upload-form-images` (multipart)

Used by [[S7 Photo Upload]].

## Body
| Field | | |
|---|---|---|
| files | required | repeated, one per photo |
| data | required | text JSON `[{questionId, subQuestionId}]`, same order as files |
| submissionId | required | from [[API Submit]] |

## Logic
- Only the TM who submitted can upload.
- Slot already filled → skipped.
- Photos go to S3 in the background and are added to the question's `attachments`.

## My notes
- 


---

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


---

# 📄 FILE: Cron/Answer Check.md

---
tags: [retail-audit, cron]
---
# Answer Check

First step of the [[Report Cron]].

- Every Yes/No question must be **Yes**.
- The licence question may be **Yes** or **Learner**.
- Anything else (No, missing) → reason `"<question>: No"` and the audit is Non Compliant.
- If any answer fails, [[Photo Checks]] are **not run**.

## My notes
- 


---

# 📄 FILE: Cron/Claim Submission.md

---
tags: [retail-audit, cron]
---
# Claim Submission

Part of [[Report Cron]]. Picks submissions one at a time, oldest first, up to 100 per run.

A submission is ready when:
- `type = retail-audit-form` and `isValidate = false`
- not locked, or its lock is older than **10 min** (a crashed run is retried)
- **and** every question has a photo, **or** it was submitted more than **30 min** ago

Claiming sets `validationLockedAt`, atomically, so two servers never take the same one.

On error: `validationError` is saved; it is retried after the lock expires.

Photos come from [[API Upload Photos]].

## My notes
- 


---

# 📄 FILE: Cron/Distribution Report.md

---
tags: [retail-audit, cron]
---
# Distribution Report

One row per **TM + distribution + month** in `tmg-todo-audit-report`. Rebuilt after every audit ([[Report Cron]]) and every hour ([[Hourly Sweep]]).

## Build
1. People = payroll Supervisors + DSRs for this TM + distribution.
2. Each person gets the status of their audit this month, or **Not Audited**.
3. People audited but no longer on payroll still count.
4. `required` = min(5, people).
5. `coverageMet` = audited ≥ required.
6. **status = Compliant if coverageMet**, else Non Compliant.

Coverage only: how many audits passed does **not** change this status. Same min(5, N) as [[Picker Rotation]].

Also stores counts (audited, compliant, non-compliant, not audited), `compliancePercent`, supervisor names and links to each [[User Report]].

Shown on the dashboard via [[Distribution Status]].

## My notes
- 


---

# 📄 FILE: Cron/Hourly Sweep.md

---
tags: [retail-audit, cron]
---
# Hourly Sweep

Part of [[Report Cron]], every hour at :15.

- Tenant: UNILEVER only.
- Takes every **active** TM × payroll distribution for the current [[Audit Window]].
- Rebuilds each [[Distribution Report]], 5 at a time.
- Why: so distributions nobody has audited yet still show on the [[Dashboard]] as Non Compliant with everyone Not Audited.

## My notes
- 


---

# 📄 FILE: Cron/Motorcycle Check.md

---
tags: [retail-audit, cron, ai]
---
# Motorcycle Check

Step 1 of [[Photo Checks]].

- Model: COCO-SSD (TensorFlow, MobileNet v2).
- Pass: "motorcycle" score **≥ 0.5**.
- If the photo is upright and below 0.5, it is tried rotated left and right; best score wins (sideways photos).
- Fail message: "Motorcycle photo is not valid (no motorcycle detected)". `detail` shows the photo size and the top 3 things the model saw.
- Fail → [[Number Plate Check]] and the rest are not tested.

## My notes
- 


---

# 📄 FILE: Cron/Number Plate Check.md

---
tags: [retail-audit, cron, ai]
---
# Number Plate Check

Step 2 of [[Photo Checks]], on the motorcycle photo.

## Read the plate
- OCR: EasyOCR.
- Province words (PUNJAB, SINDH, …) and model badges (CD70, CD125, …) are removed first.
- Every plate-shaped text is scored; one with a year and 4 digits wins.
- Output looks like `LER-13A-5447` or `ART-4693`.

## Match the bike number
- Compares with `resourceBikeNumber` from [[S6 Bike Number and Submit]].
- Both made upper case, letters and digits only.
- Pass if they share at least **half** the bike number's characters in a row.
- `LER5447` vs `LER-13A-5447` → shares `5447` (4 of 7) → pass.

## Results
- No plate → "Number plate not visible in the motorcycle photo"
- Wrong plate → "Number plate (X) does not match the bike number Y"
- Fail → [[Side Mirrors and Indicators]] not tested.

## My notes
- 


---

# 📄 FILE: Cron/Photo Checks.md

---
tags: [retail-audit, cron]
---
# Photo Checks

Runs only when [[Answer Check]] passed. Each check is a gate: the first failure stops the rest, which are saved as "not tested".

1. [[Motorcycle Check]] – motorcycle photo
2. [[Number Plate Check]] – same motorcycle photo
3. [[Side Mirrors and Indicators]] – side mirrors photo
4. [[Side Mirrors and Indicators]] – indicators photo

- Helmet has no photo check. The answer is trusted.
- Photos are read from S3. Missing photo → reason "… photo missing".
- `BYPASS_PHOTO_VALIDATION=true` → all marked "not checked" and pass.

Each result is stored in `photoChecks` on the [[User Report]].

## My notes
- 


---

# 📄 FILE: Cron/Report Cron.md

---
tags: [retail-audit, cron]
---
# Report Cron

Turns submissions into the two report collections the [[Dashboard]] reads. Runs only when `EXECUTE_CRON=true`. Time zone Asia/Karachi.

| Job | When | Does |
|---|---|---|
| safety-audit-reports | every 5 min | [[Claim Submission]] → [[Answer Check]] → [[Photo Checks]] → [[User Report]] → [[Distribution Report]] |
| safety-audit-sweep | every hour at :15 | [[Hourly Sweep]] |

## Per submission
1. Claim it ([[Claim Submission]]).
2. [[Answer Check]]. Any bad answer → Non Compliant, photos skipped.
3. Otherwise [[Photo Checks]].
4. No reasons → **Compliant**, else **Non Compliant**.
5. Add TM name, AM, GM, city, region, distributor name, area, territory.
6. Upsert one row in `tmg-todo-audit-user-report` ([[User Report]]).
7. Rebuild the [[Distribution Report]].
8. Mark the submission `isValidate: true` and write `responses.status` + `responses.reasons` (used by [[API Compliance]]).

Test it by hand: [[API Admin and Test]].

## My notes
- 


---

# 📄 FILE: Cron/Side Mirrors and Indicators.md

---
tags: [retail-audit, cron, ai]
---
# Side Mirrors and Indicators

Steps 3 and 4 of [[Photo Checks]]. Each on its own photo.

- Model: OWLv2 (`google/owlv2-base-patch16-ensemble`, local server, port 5056).
- Side mirrors pass: score **≥ 0.3**.
- Indicators pass: score **≥ 0.25**.
- Side mirrors fail → indicators not tested.
- Photo missing → "Side mirrors photo missing" / "Indicators photo missing".

## My notes
- 


---

# 📄 FILE: Dashboard/Dashboard.md

---
tags: [retail-audit, dashboard]
---
# Dashboard

Web only. Reads only the two collections the [[Report Cron]] fills, so it is fast: no AI, no joins.

## APIs (all GET, `/safety-audit/dashboard/...`)
| API | Note |
|---|---|
| `stats` | [[Stats Cards]] |
| `summary` | [[Summary]] |
| `hierarchy` | [[Hierarchy]] |
| `month-wise` | [[Month-wise]] |
| `distributions` | [[Distributions List]] |
| `users` | [[Users List]] |
| `user-report/:id` | [[User Report]] |

## Shared rules
- Filters and click-through: [[Filters and Link IDs]]
- Person status: [[Person Status]]
- Distribution status: [[Distribution Status]]
- Only TM + distribution pairs that have people on payroll are shown.
- Role: TM sees own, AM/GM their team, admins all.

## My notes
- 


---

# 📄 FILE: Dashboard/Distribution Status.md

---
tags: [retail-audit, dashboard]
---
# Distribution Status

- Each month's status comes from the [[Distribution Report]] (coverage only: audited ≥ min(5, N)).
- Over a period of several months: **Compliant only if Compliant in every month.**
- `compliancePercent` = Compliant people ÷ audited people. Shown, but does not decide the status.

Used by [[Distributions List]], [[Hierarchy]], [[Summary]], [[Stats Cards]].

## My notes
- 


---

# 📄 FILE: Dashboard/Distributions List.md

---
tags: [retail-audit, dashboard]
---
# Distributions List

`GET /safety-audit/dashboard/distributions`

- One row per TM + distribution.
- Status: [[Distribution Status]].
- Counts: Compliant / Non Compliant / Not Audited people, audits, passed %.
- `search` (name, code, city, area, territory, TM), `status` filter, paging.
- Default sort: lowest `compliancePercent` first.

## My notes
- 


---

# 📄 FILE: Dashboard/Filters and Link IDs.md

---
tags: [retail-audit, dashboard]
---
# Filters and Link IDs

Every row returns these ids; every [[Dashboard]] API accepts them back. So clicking anything filters every other view.

| Id | Format | Example |
|---|---|---|
| cityId | city upper case, `UNMARKED` if blank | `LAHORE` |
| tmId | TM email | `tm@unilever.com` |
| distributionId | `<tmEmail>:<distributorId>` | `tm@unilever.com:50250213` |
| userId | `<distributorId>:<resourceId>` | `50250213:19604113` |

## Other filters
- `region`
- `startDate` / `endDate` – period. Default: the latest month that has reports.
- Lists: `search`, `status`, `role` (users), `sortBy`, `sortOrder`, `page`, `limit` (default 15, max 200).
- [[Month-wise]] uses `year` and `groupBy`, and ignores the period.

## My notes
- 


---

# 📄 FILE: Dashboard/Hierarchy.md

---
tags: [retail-audit, dashboard]
---
# Hierarchy

`GET /safety-audit/dashboard/hierarchy`

Tree: **City → TM → Distribution → Supervisors + DSRs**.

- Every level has counts: distributions, Compliant distributions, Compliant / Non Compliant / Not Audited people.
- Each person: status ([[Person Status]]), pass rate, audits, last audit, `lastUserReportId` → [[User Report]].
- Each node has its link id ([[Filters and Link IDs]]).

## My notes
- 


---

# 📄 FILE: Dashboard/Month-wise.md

---
tags: [retail-audit, dashboard]
---
# Month-wise

`GET /safety-audit/dashboard/month-wise?year=2026&groupBy=distribution`

- One row per city / tm / distribution (default) / user.
- 12 cells: % of audits passed that month (Pakistan time).
- `average` = average of the months that have audits.
- `overall` = all rows together.
- Each month returns its `startDate`/`endDate`; click a cell = row ids + those dates on any other API ([[Filters and Link IDs]]).
- Ignores the period filter; it's always a full year.
- Default sort: worst average first.

## My notes
- 


---

# 📄 FILE: Dashboard/Person Status.md

---
tags: [retail-audit, dashboard]
---
# Person Status

One row per person (distribution + resource) over the chosen period.

- **Not Audited** – no audits in the period.
- **Compliant** – pass rate **≥ 80%** (passed audits ÷ audits).
- **Non Compliant** – below 80%.

With one month selected, each person has at most one audit, so it is simply that audit's result from the [[Report Cron]].

Used by [[Users List]], [[Hierarchy]], [[Stats Cards]].

## My notes
- 


---

# 📄 FILE: Dashboard/Stats Cards.md

---
tags: [retail-audit, dashboard]
---
# Stats Cards

`GET /safety-audit/dashboard/stats` — the top row.

| Card | Meaning |
|---|---|
| usersCompliantPercent | Compliant ÷ (Compliant + Non Compliant) people |
| compliantUsers / nonCompliantUsers / notAuditedUsers | from [[Person Status]] |
| compliantDistributions / totalDistributions | from [[Distribution Status]] |
| auditsDone | audits in the period |
| auditsPassedPercent | Compliant audits ÷ audits |
| evidenceImages | photos uploaded |

## My notes
- 


---

# 📄 FILE: Dashboard/Summary.md

---
tags: [retail-audit, dashboard]
---
# Summary

`GET /safety-audit/dashboard/summary`

- Same cards as [[Stats Cards]].
- `cities[]`: distributions, Compliant distributions, user compliance %. Worst city first.
- `mostFailedChecks[]`: how often each check failed (Motorcycle, Number Plate, Helmet, …), most first. Comes from `failedChecks` in [[Answer Check]] and [[Photo Checks]].

## My notes
- 


---

# 📄 FILE: Dashboard/User Report.md

---
tags: [retail-audit, dashboard]
---
# User Report

`GET /safety-audit/dashboard/user-report/:id`

One audit in full, from `tmg-todo-audit-user-report` (written by [[Report Cron]]):
- person (`resourceId`, name, role, payroll name, `bikeNumber`)
- every question, answer and photo
- `photoChecks` – result of each of the [[Photo Checks]] (status, score, message, plate read)
- `status`, `reasons`, `failedChecks`, `imagesCount`, `conductedAt`

Re-run one: `POST /safety-audit/test/run-report` ([[API Admin and Test]]).

## My notes
- 


---

# 📄 FILE: Dashboard/Users List.md

---
tags: [retail-audit, dashboard]
---
# Users List

`GET /safety-audit/dashboard/users`

- One row per Supervisor / DSR.
- Status: [[Person Status]]. Pass rate, audits, images, last audit, latest reasons.
- `lastUserReportId` → [[User Report]].
- `search`, `status`, `role` filters, paging.
- Default sort: lowest pass rate first.

## My notes
- 


---

# 📄 FILE: Data/Collections.md

---
tags: [retail-audit, data]
---
# Collections

| Collection | Written by | Holds |
|---|---|---|
| `tmg-user-payrol` | import | People per distributor (`project: RETAIL_AUDIT`, `tm_emails`, `distributorCode`, `employee_code`) → [[Picker Rotation]] |
| `tmg-survey` | setup | The form → [[Template IDs]] |
| `tmg-survey-submission` | [[API Submit]], [[API Upload Photos]] | Raw audit (`type: retail-audit-form`, `isValidate`) |
| `tmg-todo-audit-user-report` | [[Report Cron]] | One row per audit → [[User Report]] |
| `tmg-todo-audit-report` | [[Report Cron]], [[Hourly Sweep]] | One row per TM + distribution + month → [[Distribution Report]] |

## My notes
- 


---

# 📄 FILE: Data/Template IDs.md

---
tags: [retail-audit, data]
---
# Template IDs

Form `6af455756f200673bae1e267`. All ids start with `6af455716f200673bae1e2`. The app should read them from [[API Form Template]].

| Question | id | Radio | Choices | Photo |
|---|---|---|---|---|
| driving_license | 1762800001001 | …e24b | Yes …e248, No …e249, Learner …e24a | …e24c |
| helmet | 1762800001002 | …e251 | Yes …e24f, No …e250 | …e252 |
| side_mirrors | 1762800001003 | …e257 | Yes …e255, No …e256 | …e258 |
| indicators | 1762800001004 | …e25d | Yes …e25b, No …e25c | …e25e |
| motorcycle_picture | 1762800001000 | – | – | …e246 |

Used in [[S4 Questions]], [[API Submit]], [[API Upload Photos]].

## My notes
- 
