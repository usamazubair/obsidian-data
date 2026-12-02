---
tags: [ebm, business-logic, shared]
---
# Roles and Route Scoping

EBM roles: **TM**, **AM**, **RM** (plus ADMIN / SUPER_ADMIN).

## Which routes a user sees
- **ADMIN / SUPER_ADMIN:** every route in the city.
- **Everyone else:** only routes listed in their `areasAssigned` — the entry whose `code` = the city, its `children[].code` = route names.
- No routes left → 404 `"No routes assigned to this user in <city>/<category>"`.

Used by [[GET Home Details]] and [[GET Routes Listing]]. (The Shops / Map / Summary tabs and Shop Details do **not** re-check this — they trust the route code sent.)

## Territories (market share)
- **TM:** own territory = their user name (`user` field).
- **AM / RM:** territories of the TMs under them — one Mongo aggregation (`tmg-user-hierarchy` → `tmg-user`), cached **15 min** in Redis.
- **Others:** no limit.
See [[Territory Scoping]] and [[Home Market Share Tile]].

## Visits are per user
Visited / follow-ups / submitted visits always use **this user's** own submissions (`submittedBy` or `userEmail`).

## My notes
- 
