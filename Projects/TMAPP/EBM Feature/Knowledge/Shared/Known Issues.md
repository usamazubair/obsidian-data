---
tags: [ebm, shared, issues]
---
# Known Issues

Things in the code worth a decision. Not bugs anyone reported yet.

1. **Follow-ups filter chips.** `filters[]` returns Call / Visit / Missed chips, but `?filter=` only accepts All / Overdue / Today / Upcoming — sending `Call` gives 400. [[GET Home Follow-ups]]
2. **Market visit distance check.** [[POST Submit Market Visit]] rejects only beyond **5000 km**, but the message says "not within 100 meters". [[Generic Submit Rules]]
3. **Outlet visit has no duplicate check.** [[POST Submit Outlet Visit]] inserts every call (the comment mentions dedup; the code has none). Missed visits do check.
4. **Daily Reports uses role ADMIN for EBM**, and only counts submissions with `userId` — outlet visit checklists use `submittedBy`. [[Daily Reports Cron]]
5. **Market share segment `biscuit` vs folder `biscut`.** Default segment is `biscuit`; data folder is spelled `biscut` in places. [[GET Market Share]]
6. **Market share dummy.** Home shows a fixed dummy tile (44%, "+2.1 pts vs Q1") when the file is missing. [[Home Market Share Tile]]
7. **`total_mro` dummy** (12345 K) when no route has the field. [[Home Stat Tiles]]
8. **Visit form `distance: 100`** is a fixed value. [[GET Outlet Visit Form]]
9. **Route detail tabs don't check route ownership** — any EBM user can open any route code. [[Roles and Route Scoping]]
10. **Home "visited before today" is all categories, "today" is this category** — on purpose, but easy to misread. [[Daily Shop Lock]]

## My notes
- 
