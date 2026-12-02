---
tags: [retail-audit, business-logic]
---
# Payroll Resources

Who can be audited comes from **`tmg-user-payrol`** — not from the user list.

- Rows: `tenant`, `project: RETAIL_AUDIT`, `distributorCode` = the distribution, non-empty `employee_code` and `full_name`.
- TM: only rows whose `tm_emails` contains the TM. SUPER_ADMIN: all rows.
- `resourceId` = `employee_code` (names are not unique — two "Muhammad Waqas" can exist).
- `designation` = `Supervisor` → Supervisor list. Anything else (DSR, RBA, …) → DSR list.
- Duplicate employee codes are shown once. Sorted by name.
- `payroll` = `full_name`, the name the TM must type. [[Typed Name Match]]

Used by [[Picker Rotation]], [[POST Submit Audit]], [[Rebuild Distribution Report]], [[Hourly Sweep Cron]], [[GET Compliance Target]], and the dashboard (only TM + distribution pairs on payroll are shown).

## My notes
- 
