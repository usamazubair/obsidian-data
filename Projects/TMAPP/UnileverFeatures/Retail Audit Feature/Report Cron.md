# 📄 FILE: Cron/Answer Check.md

---
tags: [retail-audit, cron]
---
# Answer Check

First step of the [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Report Cron]].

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

Part of [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Report Cron]]. Picks submissions one at a time, oldest first, up to 100 per run.

A submission is ready when:
- `type = retail-audit-form` and `isValidate = false`
- not locked, or its lock is older than **10 min** (a crashed run is retried)
- **and** every question has a photo, **or** it was submitted more than **30 min** ago

Claiming sets `validationLockedAt`, atomically, so two servers never take the same one.

On error: `validationError` is saved; it is retried after the lock expires.

Photos come from [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/APIS/API Upload Photos]].

## My notes
- 


---

# 📄 FILE: Cron/Distribution Report.md

---
tags: [retail-audit, cron]
---
# Distribution Report

One row per **TM + distribution + month** in `tmg-todo-audit-report`. Rebuilt after every audit ([[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Report Cron]]) and every hour ([[Hourly Sweep]]).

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

Part of [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Report Cron]], every hour at :15.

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

Test it by hand: [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/APIS/API Admin and Test]].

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