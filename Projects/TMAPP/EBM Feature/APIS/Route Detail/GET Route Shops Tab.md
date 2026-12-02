---
tags: [ebm, api]
method: GET
path: /shops/shopsByRoute
---
# GET Route Shops Tab

`GET /shops/shopsByRoute?city=lahore&route=R123&category=all&issueType=Stocked Out,Assortment&visitStatus=Not Visited&sortBy=Distance&latitude=&longitude=`

(no `type`, or any `type` other than `map` / `summary`)

**Purpose:** every outlet on one route, with filters and sorting.

## Params
| Param | | |
|---|---|---|
| city, route | required | |
| category | optional | |
| issueType | optional | multi, comma-separated: `Stocked Out`, `Stockout Soon`, `Assortment`, `Productivity` (`All` = none). OR-ed |
| visitStatus | optional | `All` / `Visited` / `Not Visited` |
| sortBy | optional | `Distance` (default) / `Priority` / `MTD Sales` / `Name A-Z` |
| latitude, longitude | optional | |

## Logic
1. Read `route_<route>/shops_api.json` **Listing** (all shops, not just TodoList) and, in parallel, the shop ids this user has a visit for on this route (`ebm-outlet-survey`, any date).
2. Empty → 404.
3. Per shop: flags, `total_issues`, `distance_km`, `visited`. [[Shop Issue Flags]]
4. Filter chip counts from the full list. Then filter and sort. [[Shop Filters and Sorting]]

## Response
`count`, `totalCount`, `filters {issueType[], visitStatus[]}`, `sortOptions[]`, `sortBy`, `issueType[]`, `visitStatus`, `shops[]` (name, id, status flags + colours, `outofstock_status` = alias of `stocked_out_status`, sales fields, `co_ordinates`, `total_issues`, `distance_km`, `visited`).

## My notes
- 
