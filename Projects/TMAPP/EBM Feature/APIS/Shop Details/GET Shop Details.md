---
tags: [ebm, api]
method: GET
path: /shops/:city/:route_id/:shop_id
---
# GET Shop Details

`GET /shops/{city}/{route_id}/{shop_id}?category=all`

**Purpose:** the Shop Details screen for one outlet.

## Logic
1. Read `route_<route_id>/shop_details/<shop_id>.json`. Missing → 404 `"No shop details found…"`.
2. Build the sections: [[Outlet Health and Key Numbers]] and [[SKU and Brands Section]].
3. `total_issues` = same 0–3 count as everywhere. [[Shop Issue Flags]]

## Response
`id`, `name`, `routeCode`, `city`, `category`, `co_ordinates`, `distributor_code`, `distributor_name`, `visit_frequency`, `total_issues`, `status`, `outletHealth`, `keyNumbers`, `trends {salesYtd, salesMtd, stockMtd}`, `orderTimeline[]` (0–1 entry), `skuBrands`.

UNILEVER/RB use the same URL but get the generic shop detail.

## My notes
- 
