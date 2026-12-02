---
tags: [ebm, api]
method: GET
path: /allRoutes/:city/routesListings
---
# GET Routes Listing

`GET /allRoutes/{city}/routesListings?category=all&type=allRoutes&region=&area=&territory=&latitude=&longitude=`

**Purpose:** the Routes screen — every route card, plus the one route to do a **market visit** on.

## Params
| Param | | |
|---|---|---|
| city (path) | required | |
| category | optional | `all` default |
| type | optional | `allRoutes` (default) / `marketVisit` — which list the filters apply to |
| region, area, territory | optional | exact match, case-insensitive |
| latitude, longitude | optional | nearest route first |

## Logic
1. EBM only; reads `all/route.json` for the city + category → none → 404.
2. Keep the user's routes. [[Roles and Route Scoping]]
3. Build a card per route; distance = nearest TodoList shop. [[Route Cards and Market Visit]]
4. Location given → sort cards nearest first.
5. Filters apply to `routes_data` when `type=allRoutes`, to `marketVisit` when `type=marketVisit`; the other list stays full.
6. `marketVisit` = the single card with the most `total_red_flags`.
7. `filter[]` = Area / Region / Territory dropdowns from **all** scoped cards (never shrink).

## Response
`city`, `category`, `type`, `lastUpdated`, `routes_data[]`, `marketVisit[]` (0 or 1), `filter[]`.

UNILEVER/RB use the same URL but get the generic listing.

## My notes
- 
