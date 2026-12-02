---
tags: [retail-audit, business-logic]
---
# Who Can Audit

- **Audit (app):** only `TM` and `SUPER_ADMIN`. Everyone else gets 403 `"Retail audit is only available for TM and Super Admin."` on [[GET Picker]], [[GET Form Template]], [[POST Validate Licence]], [[POST Submit Audit]].
- **TM** sees only payroll people where `tm_emails` has their email. **SUPER_ADMIN** sees everyone in the distribution. [[Payroll Resources]]
- **Photos:** only the TM who submitted can upload. [[Photo Upload Rules]]
- **Dashboard:** everyone, narrowed by role. [[Dashboard Scope and Filters]]
- **Testing APIs:** mostly ADMIN / SUPER_ADMIN. See [[APIS]].

## My notes
- 
