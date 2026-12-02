---
tags: [ebm, api]
method: GET
path: /shops/shopsByRoute?type=map
---
# GET Route Map Tab

`GET /shops/shopsByRoute?type=map&city=lahore&route=R123&category=all&latitude=&longitude=`

**Purpose:** map pins for every outlet on the route, coloured and numbered in a visiting order.

## Logic
1. Read only `route_<route>/shops_api.json` Listing (no Mongo). Empty → 404.
2. Per pin: `color`, `distance_km`, `sales`/`monthly_sales` (= `sales_by_value`), `stockoutCount`, `stockoutSoonCount`, `assortmentCount`.
3. Drop shops without a real location (outside Pakistan's box). [[Map Pins and Visit Order]]
4. Number the pins with a nearest-neighbour walk from the user; sum `totalDistanceKm`.
5. Count pins per colour.

## Response
`totalShops` (= pins drawn), `unlocatedShops`, `totalDistanceKm`, `colorCounts {red, orange, purple, blue, green}`, `pins[]` sorted by `sequence`.

## My notes
- 
