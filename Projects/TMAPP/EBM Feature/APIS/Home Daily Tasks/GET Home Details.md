---
tags: [ebm, api]
method: GET
path: /home/details
---
# GET Home Details

`GET /home/details?city=lahore&category=all&latitude=31.5&longitude=74.3`

**Purpose:** the EBM home screen — target pace, KPI tiles, market share tile, today's visited count and the **10 daily action shops**.

## Params
| Param | | |
|---|---|---|
| city | required | |
| category | optional | `all` default. [[Route Categories]] |
| latitude, longitude | optional | sort shops nearest first. [[Distance Rule]] |
| statusFilter | optional | `All` / `Stockout` / `Stockout Soon` / `Unoptimized Assortment` |
| maxPriority | optional | 0–4: only shops with ≤ that many issues, issues-first sort |
| segment, scope | optional | market share file; default `biscuit` / `all` |

## Logic
1. EBM only; `city` required.
2. Read in parallel: `all/route.json`, the market share file, and (AM/RM) the territories under them.
3. Keep only the user's routes. [[Roles and Route Scoping]] None → 404 `"No routes assigned to this user…"`.
4. Pool = every scoped route's **TodoList** shops that have a status chip (stockout, stockout soon or assortment). [[Shop Issue Flags]]
5. Tiles: [[Home Stat Tiles]]. Pace: [[Relative Target]]. Market share: [[Home Market Share Tile]].
6. Pick today's 10 shops with the [[Daily Shop Lock]].
7. Hide shops visited (ever, by this user in this city). [[Visit Types and Visited Rule]]
8. Apply `maxPriority`, sort, then read each shop's route `shops_api.json` for its brand lists → status chips + density.
9. Filter chip counts are from the whole pool; then `statusFilter` narrows the list.

## Response (main fields)
`relativeTarget`, `relativeTargetColor`, `relativeTargetDescription`, `todayTarget`, `todaySales`, `todayLabel`, `lastUpdated`, `marketShare`, `stockouts`, `productivity`, `assortment`, `sales`, `target`, `total_mro`, `visited {count, total: 10, allDone, title, description}`, `filters[]`, `shops[]`.

Each shop: `id`, `shop_code`, `name`, `route_name`, `distributor_*`, `co_ordinates`, `distance_km`, `distance_label`, `total_issues`, `flags`, `status[]`, `density`, and `stockout` / `tobeStockedOut` / `assortment` blocks `{brands, count, colors}` (only when count > 0).

## Errors
- 400 `city is required`, invalid `category` / `statusFilter` / `maxPriority`
- 404 `No route data found for <city>/<category>`

## My notes
- 
