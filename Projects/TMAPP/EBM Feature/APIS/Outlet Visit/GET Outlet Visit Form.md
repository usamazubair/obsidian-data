---
tags: [ebm, api]
method: GET
path: /survey/form/:city
---
# GET Outlet Visit Form

`GET /survey/form/{city}?routeCode=R123&shopCode=S456&category=all`

`:dist_id` in the path is read as the **city** for EBM.

**Purpose:** the visit checklist for one shop — one question per live issue.

## Logic
1. EBM (any non-UNILEVER tenant reaches this; it checks EBM). `city`, `routeCode`, `shopCode` required.
2. In parallel: read `shop_details/<shop>.json` (missing → 404) and the user's **last visit** to this shop (`ebm-outlet-survey`, newest `conductedAt`).
3. Build questions from the shop's brand/SKU lists. [[Issue Questions]]
4. Nothing is read from or written to a survey template — generated fresh each time.

## Response
`shopCode`, `shopName`, `routeCode`, `imagesLimit: 2`, `city`, `category`, `tenant`, `distance: 100`, `shopDetails {shopCode, route_code, shopName, distributor_name, last_visit, co_ordinates}`, `uniqueBrandCount`, `issuesToReview[]` (Stockout / Stockout Soon / Assortment with their brands), `questions[]`.

`?type=retail-audit-form` on the same URL returns the Retail Audit form instead (any tenant).

## My notes
- 
