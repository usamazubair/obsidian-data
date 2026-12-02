---
tags: [retail-audit, home]
---
# Retail Audit Feature

## What it is
Once a month, a **TM** audits the bike safety of the **Supervisors and DSRs** of each distribution they own. The app collects 4 Yes/No answers, a licence check and 5 photos. A **cron** checks the answers and photos with AI and decides Compliant or Non Compliant. A **web dashboard** shows the results by city, TM, distribution and person.

## How it flows
```mermaid
flowchart LR
  A[GET Picker] --> B[GET Form Template]
  B --> C{Licence answer}
  C -->|Yes / Learner| D[POST Validate Licence]
  C -->|No| E
  D -->|licenceToken| E[POST Submit Audit]
  E -->|submissionId| F[POST Upload Photos]
  F --> G[[Process Submissions Cron]]
  G --> H[(User report)]
  G --> I[(Distribution report)]
  J[[Hourly Sweep Cron]] --> I
  H --> K[Dashboard APIS]
  I --> K
```

## Key rules
- One month = one audit window: [[Audit Window]]
- Only TM and Super Admin can audit: [[Who Can Audit]]
- At least min(5, people) audits per distribution per month: [[Coverage Rule]]
- Who the TM can pick: [[Picker Rotation]]
- One audit = Compliant only if every answer is Yes and every photo check passes: [[Audit Result Rule]]
- AI used: [[AI Tools Overview]]

## Folders
- [[APIS]] – app, dashboard and testing APIs
- [[CRONS]] – the two crons and their steps
- [[Knowledge]] – business rules, AI logic and data

## Code
`sa-gtm-backend/src/modules/safety-audit/` (+ `provider/unilever-safety-audit.ts`, `src/helper/easyocr`, `src/helper/owlv2`).

## My notes
- 
