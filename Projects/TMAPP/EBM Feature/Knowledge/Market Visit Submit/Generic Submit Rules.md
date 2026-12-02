---
tags: [ebm, business-logic, market-visit]
---
# Generic Submit Rules

`POST /submit` is shared by all tenants. EBM steps:

1. Location is converted to **GeoJSON**.
2. Market visit farther than **5000 km** from the shop → **400** (the message says "100 meters" — see [[Known Issues]]).
3. EBM: validates `category` ([[Route Categories]]).
4. EBM: adds `routeInfo` from `route.json`, plus `date_data` and `hierarchy`.
5. Same `conductedAt` for the same `userId` → "Duplicate Submission".
6. Uploads the files, then inserts into `tmg-shop-submission` ([[EBM Collections]]).

(RB has its own daily de-dupe; not used by EBM.)

Visit types: [[Visit Types and Visited Rule]]
API: [[POST Submit Market Visit]]

## My notes
-
