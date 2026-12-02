---
tags: [ebm, business-logic, home]
---
# Daily Shop Lock

The Home "Today's tasks" list is **locked for the day**, so the TM sees the same shops all day.

## Where it is stored
Collection `tmg-ebm-home-daily-shops`, one doc per **tenant + userEmail + city + category + UTC date**. Holds up to **10** shop ids.

## First call of the day
1. Pool = actionable shops from the route **TodoList** blocks of the user's scoped routes ([[Roles and Route Scoping]]).
2. Remove shops that:
   - were visited **before today** (any category; `ebm-outlet-survey` or `ebm-outlet-survey-missed`)
   - were visited **today in this category**
   - are already locked **today in another category**
3. Sort: **distance first** ([[Distance Rule]]), then **issues** (`total_issues` desc).
4. Take the top 10 and save with `$setOnInsert` (fire-and-forget, not awaited).

## Later calls the same day
- Read the locked ids.
- Shops **visited today** stay in the lock but are **hidden** from the list. They are **not** replaced.
- If fewer than 10 locked shops are still eligible (not visited historically), it **tops up** from the pool with `$addToSet`.
- **Visited count** = today's visits whose shop is in the locked set.

## `maxPriority`
If sent, keeps only shops with `total_issues ≤ maxPriority` and sorts **issues first**, then distance.

## Edge cases
- A shop whose `shops_api.json` entry has no chip is skipped.
- The date is UTC, so the lock rolls over at 05:00 PKT.

API: [[GET Home Details]] · Visits: [[Visit Types and Visited Rule]]

## My notes
-
