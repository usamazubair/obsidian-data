---
tags: [ebm, home]
---
# EBM Feature

## What it is
**EBM** is one tenant of the GTM app (tenant id 2, beside UNILEVER and RB). Its field users (**TM**, **AM**, **RM**) visit retail outlets on their routes. The app shows which shops have problems (stockouts, stockout soon, unoptimized assortment, low productivity), sends the user to the worst and nearest ones, records each visit as a checklist, and tracks follow-ups and market share.

Everything is split by **category**: `all`, `core`, `v-added`. [[Route Categories]]

## Features
| # | Feature | APIs | Knowledge |
|---|---|---|---|
| 1 | Categories | [[GET Categories Filter]] | [[Route Categories]] |
| 2 | Home – Daily Tasks | [[GET Home Details]] | [[Daily Shop Lock]], [[Home Stat Tiles]], [[Relative Target]], [[Home Market Share Tile]] |
| 3 | Follow-ups | [[GET Home Follow-ups]] | [[Follow-up Lifecycle]], [[Follow-up Buckets and Types]] |
| 4 | Routes Listing | [[GET Routes Listing]] | [[Route Cards and Market Visit]] |
| 5 | Route Detail (Shops / Map / Summary tabs) | [[GET Route Shops Tab]], [[GET Route Map Tab]], [[GET Route Summary Tab]] | [[Shop Filters and Sorting]], [[Map Pins and Visit Order]], [[Route Summary Pace]] |
| 6 | Shop Details | [[GET Shop Details]] | [[Outlet Health and Key Numbers]], [[SKU and Brands Section]] |
| 7 | Outlet Visit (checklist) | [[GET Outlet Visit Form]], [[POST Submit Outlet Visit]], [[POST Mark Visit Missed]], [[POST Upload Visit Images]], [[GET Submitted Visits]] | [[Issue Questions]], [[Visit Types and Visited Rule]] |
| 8 | Market Share | [[GET Market Share]] | [[Territory Scoping]], [[Rank Trend and City Average]] |
| 9 | Market Visit Submit (generic) | [[POST Submit Market Visit]] | [[Generic Submit Rules]] |
| – | Reports | – | [[Daily Reports Cron]], [[Process Files Job]] |

## The day of a TM
```mermaid
flowchart LR
  A[Home: 10 daily action shops] --> B[Shop Details]
  B --> C[Outlet Visit form]
  C -->|Resolved / Follow-up / N.A.| D[Submit visit]
  C -->|shop closed| M[Mark missed]
  D --> E[Upload up to 2 images]
  D --> F[Follow-ups list]
  M --> F
  G[Routes Listing] --> H[Route: Shops / Map / Summary]
  H --> B
  I[Market Share] 
```

## Shared rules
- [[Shop Issue Flags]] – the 4 flags and the 0–3 issue count used everywhere
- [[Roles and Route Scoping]] – who sees which routes
- [[Distance Rule]] – how "nearest" is worked out
- [[Data Files Layout]] – where every number comes from
- [[Data Source Files vs Postgres]]
- [[EBM Collections]]
- [[Known Issues]]

## Code
`sa-gtm-backend/src/modules/*/provider/ebm-*.ts` — `ebm-home`, `ebm-routes-listing`, `ebm-route-shops`, `ebm-outlet-survey`, `ebm-visits`; plus `categories.service.ts` and the EBM branch of `app.service.ts#submit`.

## My notes
- 
