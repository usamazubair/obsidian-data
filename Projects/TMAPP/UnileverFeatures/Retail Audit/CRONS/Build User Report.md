---
tags: [retail-audit, cron, cron-step]
---
# Build User Report

Step 2 of the [[Process Submissions Cron]]. Also used by [[POST Test Run TM]] and [[POST Test Run Report]].

## Logic
1. **Answers** — every Yes/No must be Yes, licence Yes or Learner. Any other → reason, and photos are **not** checked. [[Answer Rules]]
2. **Photos** — only if answers passed: [[Photo Check Chain]]. Uses `responses.resource.bikeNumber` for the plate match.
3. **Status** — no reasons → `Compliant`, else `Non Compliant`. [[Audit Result Rule]]
4. **Context** — added so the dashboard never joins:
   - TM name (from `tmg-user`, else hierarchy), AM, GM, city, region (`tmg-user-hierarchy`)
   - distributor name (TM's `areasAssigned`, else `route.json`), area, territory
5. **Upsert** `tmg-todo-audit-user-report` by `submissionId`:
   `resource` (incl. `bikeNumber`), `questions` (answer + photos), `photoChecks`, `status`, `reasons`, `failedChecks`, `imagesCount`, `conductedAt`, `validatedAt`, window dates.
6. [[Rebuild Distribution Report]], then save its id as `auditReportId` on the user report.

Read it with [[GET Dashboard User Report]].

## My notes
- 
