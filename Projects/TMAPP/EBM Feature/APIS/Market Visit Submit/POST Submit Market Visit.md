---
tags: [ebm, api]
method: POST
path: /submit
---
# POST Submit Market Visit

`POST /submit` — multipart. Shared by every tenant; EBM has extra steps.

**Purpose:** the older generic shop submission (photo + geo tag), used for market visits.

## Body
| Field | |
|---|---|
| files | photos |
| data | JSON text: `tenant`, `isMarketVisit`, `shopInfo {coordinates}`, `conducted_at`, `category`, `current_movement_state`, `current_light_state`, `time_spent_on_submission`, and the submission fields (`geo_tag_location {latitude, longitude, accuracy}`, …) |
| route_id | text |
| shop_id, city | JSON-encoded text |

## Logic
1. `geo_tag_location` → stored as GeoJSON point.
2. Market visit with both locations → distance check. [[Generic Submit Rules]]
3. **EBM only:**
   - `category` validated (bad → 400), default `all`.
   - Read `route_<route>/route.json` → save `routeInfo {region, area, territory}`.
   - Save `date_data {month, day, year}` and the user's `hierarchy`.
4. Same user + same `conductedAt` already saved → `"Duplicate Submission"` (not an error code).
5. Upload files, insert into `tmg-shop-submission`.

## Response
`{ "message": "Response Submitted Successfully", "isSuccessfull": true }`

These submissions feed the [[Daily Reports Cron]].

## My notes
- 
