---
tags: [ebm, index]
---
# APIS

All need `Authorization: Bearer <token>` and an **EBM** user (else 400 `"User should be EBM user"`, where checked). Every response has `message` and `isSuccessfull`.

Common query params: `city` (lower-cased), `category` (`all` default / `core` / `v-added`, anything else → 400), `latitude` + `longitude` (optional, for distance).

## By feature
**Categories** — [[GET Categories Filter]]
**Home – Daily Tasks** — [[GET Home Details]]
**Follow-ups** — [[GET Home Follow-ups]]
**Routes Listing** — [[GET Routes Listing]]
**Route Detail** — [[GET Route Shops Tab]] · [[GET Route Map Tab]] · [[GET Route Summary Tab]]
**Shop Details** — [[GET Shop Details]]
**Outlet Visit** — [[GET Outlet Visit Form]] · [[POST Submit Outlet Visit]] · [[POST Mark Visit Missed]] · [[POST Upload Visit Images]] · [[GET Submitted Visits]]
**Market Share** — [[GET Market Share]]
**Market Visit Submit** — [[POST Submit Market Visit]]

## Same URL, other tenants
Several URLs are shared with UNILEVER/RB; the service checks the tenant and sends EBM to its own provider:
| URL | EBM goes to |
|---|---|
| `GET /home/details` | `getEbmHome` |
| `GET /allRoutes/:city/routesListings` | `getEbmRoutesListing` |
| `GET /shops/shopsByRoute` | map / summary / shops by `?type` |
| `GET /shops/:city/:route_id/:shop_id` | `getEbmShopDetail` |
| `GET /survey/form/:dist_id` | `getEbmOutletSurvey` (non-UNILEVER) |
| `POST /survey/form-submit` | `submitEbmOutletSurvey` |
| `POST /survey/upload-form-images` | `uploadEbmOutletSurveyImages` |
| `GET /survey/submitted/form/all` | `getEbmSubmittedForms` |

## My notes
- 
