---
tags: [ebm, cron]
schedule: "18:30 daily"
name: reports
---
# Daily Reports Cron

**Name:** `reports` — **Schedule:** `0 30 18 * * *` (18:30 Pakistan time). Also callable: `POST /execute-cron` (logged in; body `config` can replace the default list).

## Logic
1. Skip unless `EXECUTE_CRON=true`.
2. Runs a list of configs one by one. Default list:

| Tenant | TM report | Monthly TM | All-times TM | Outlet report | Role | Bucket |
|---|---|---|---|---|---|---|
| RB | ✔ | ✔ | ✔ | ✔ | TM | `S3_BUCKET_FOR_RB_REPORT_UPLOAD` |
| **EBM** | – | – | ✔ | ✔ | **ADMIN** | `S3_BUCKET_FOR_EBM_REPORT_UPLOAD` |

## EBM: all-times TM report
- Users: `tmg-user` with `tenant: EBM`, `role: ADMIN`, not disabled.
- Range: month of the tenant's **first** submission → end of the current month.
- Per user, per day: count of **unique shops** in `tmg-shop-submission` (by `userId`, `conductedAt` up to yesterday 23:59).
- Builds an Excel sheet (one column per day), sorted by name.
- Upload: `public/data/production/tm-report-all/tm_report_all_times.xlsx`.

## EBM: outlet report
- Users: `tmg-user` with `tenant: EBM`, `role: ADMIN`, grouped by city.
- Range: 1st of this month → today 23:59.
- One row per submission: TM name, shop code, route code, longitude, latitude, accuracy, signed photo link (~30 days), distance, `conductedAt`.
- Upload per city: `public/data/production/<city>/outlet_report.json.gz`, and all cities: `public/data/production/tm-report-all/outlet_report.json.gz`.

Reads submissions made by [[POST Submit Market Visit]] (they carry `submission.file` and `geo_tag_location`).

## Notes
- The EBM config uses role **ADMIN**, not TM — so only ADMIN users get rows. Check this is intended.
- Outlet visit checklists ([[POST Submit Outlet Visit]]) use `submittedBy`, not `userId`, so they are **not** counted here.

## My notes
- 
