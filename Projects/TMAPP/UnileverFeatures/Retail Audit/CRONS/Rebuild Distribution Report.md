---
tags: [retail-audit, cron, cron-step]
---
# Rebuild Distribution Report

Step 3 of the [[Process Submissions Cron]], and the whole job of the [[Hourly Sweep Cron]].

One document per **TM + distribution + month** in `tmg-todo-audit-report` (unique key).

## Logic
1. People = payroll Supervisors + DSRs of this TM + distribution. [[Payroll Resources]]
2. This month's user reports for the same TM + distribution.
3. Each person → status of their audit, or **Not Audited**.
4. People audited but no longer on payroll still count.
5. Counts: `eligibleCount`, `auditedCount`, `compliantCount`, `nonCompliantCount`, `notAuditedCount`.
6. `required = min(5, eligibleCount)`; `coverageMet = auditedCount ≥ required`.
7. **`status = coverageMet ? Compliant : Non Compliant`** — coverage only. [[Distribution Compliance Rule]]
8. `compliancePercent` = Compliant ÷ audited (info only).
9. Also saves `supervisorNames`, `resources[]` (with `userReportId`, `reasons`), `userReportIds`, TM/city context, `updatedAt`.

## My notes
- 
