---
tags: [ebm, data, shared]
---
# EBM Collections

| Collection | Written by | Read by |
|---|---|---|
| `tmg-shop-submission` | [[POST Submit Outlet Visit]] (`type: ebm-outlet-survey`), [[POST Mark Visit Missed]] (`ebm-outlet-survey-missed`), [[POST Submit Market Visit]] (no type), [[POST Upload Visit Images]] (attachments) | Home, Shops tab, Visit form (last visit), Follow-ups, Submitted Visits, [[Daily Reports Cron]] |
| `tmg-ebm-home-daily-shops` | [[GET Home Details]] | [[Daily Shop Lock]] — one doc per user + city + category + date (unique) |
| `tmg-user` | – | name, role, `areasAssigned`; report users |
| `tmg-user-hierarchy` | – | AM/RM → TM territories, user hierarchy on submit |

## Indexes made by the code
- `tmg-ebm-home-daily-shops`: `tenant + userEmail + city + category + date` (unique)
- `tmg-shop-submission`: `ebm_followups_lookup` (tenant, city, category, submittedBy, formData.type, formData.dueDate) and `ebm_followups_latest_visit` (… shopId, conductedAt desc)

## Submission fields (outlet visit)
`tenant, shopId, routeId, category, city, conductedAt, responses[], attachments[], type, submittedBy, userEmail, userName, startedAtDate, createdAt, formData {type?, dueDate?, dueType?, formAvailable?}, feedback?`

## My notes
- 
