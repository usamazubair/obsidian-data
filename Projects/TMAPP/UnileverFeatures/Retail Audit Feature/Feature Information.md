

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
- Cron: [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Report Cron]]
- Dashboard: [[Dashboard]]
- Rules: [[Audit Window]], [[Picker Rotation]], [[Entered Name Match]], [[Licence Validation]], [[Submit Checks]]
- Data: [[Collections]], [[Template IDs]]
- APIs: [[API Picker]], [[API Form Template]], [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/APIS/API Validate Licence]], [[API Submit]], [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/APIS/API Upload Photos]], [[API Compliance]], [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/APIS/API Admin and Test]]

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




---

# 📄 FILE: Dashboard/Dashboard.md

---
tags: [retail-audit, dashboard]
---
# Dashboard

Web only. Reads only the two collections the [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Report Cron]] fills, so it is fast: no AI, no joins.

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

With one month selected, each person has at most one audit, so it is simply that audit's result from the [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Report Cron]].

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

One audit in full, from `tmg-todo-audit-user-report` (written by [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Report Cron]]):
- person (`resourceId`, name, role, payroll name, `bikeNumber`)
- every question, answer and photo
- `photoChecks` – result of each of the [[Photo Checks]] (status, score, message, plate read)
- `status`, `reasons`, `failedChecks`, `imagesCount`, `conductedAt`

Re-run one: `POST /safety-audit/test/run-report` ([[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/APIS/API Admin and Test]]).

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
| `tmg-survey-submission` | [[API Submit]], [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/APIS/API Upload Photos]] | Raw audit (`type: retail-audit-form`, `isValidate`) |
| `tmg-todo-audit-user-report` | [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Report Cron]] | One row per audit → [[User Report]] |
| `tmg-todo-audit-report` | [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Report Cron]], [[Hourly Sweep]] | One row per TM + distribution + month → [[Distribution Report]] |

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

Used in [[S4 Questions]], [[API Submit]], [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/APIS/API Upload Photos]].

## My notes
- 
