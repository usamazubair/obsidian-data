---
tags: [ebm, data, shared]
---
# Data Files Layout

EBM numbers come from **pre-computed JSON files** (made outside this backend), read with `readFile` (Redis-cached). Visits come from Mongo. [[Data Source Files vs Postgres]]

```
data/EBM/<city>/<category>/
├── routes/
│   ├── all/route.json                       ← every route: KPIs + TodoList (Home, Routes Listing)
│   ├── route_<route>/route.json             ← one route (generic submit → region/area/territory)
│   ├── route_<route>/shops_api.json         ← Listing (all shops) + TodoList (Shops, Map, Home chips)
│   ├── route_<route>/shop_details/<shop>.json ← one shop (Shop Details, Visit form, Follow-ups)
│   └── route_summary/route_<route>/
│       ├── summary.json                     ← sales, targets, pace, day-wise (Summary tab)
│       └── shops_api.json                   ← outlet alert flags (Summary tab)
└── market_share/<segment>/all/all/<scope>/monthly/ms_stats_monthly_<scope>.json  ← Market Share
```
`<category>` = `all` / `core` / `v-added` ([[Route Categories]]). Old cities may still have `data/EBM/<city>/routes` (no category) — only the jobs code falls back to that.

## Key fields
- **route.json (all):** `route_name`, `total_outlet`, `productivity_percentage`, `stocked_out_percentage`, `to_be_stocked_out_percentage`, `assortment_percentage`, `average_invoice_value`, `productive_call_per_day`, `lpc`, `target`, `target_achieved`, `sales`, `total_mro`, `whitespaces_percentage`, `region`, `area`, `territory`, `total_red_flags`, `monthly_comparison`, `last_updated` (dd-mm-yyyy), `TodoList[]`
- **shops_api.json:** `Listing[]` and `TodoList[]` with flags, colours, sales, `curr_oos_brands`, `tobe_stockedout_brands`, `missed_skus`, `co_ordinates`
- **shop_details:** the above + `suggested_skus`, `current_skus`, `brands_info{}`, `monthly_sales`, `drop_date`, `drop_size`, trends, `visit_frequency`
- **market share:** `{ <territory>: { "MM-YY": { market_share_volume_pct, benchmark_share_volume_pct, … } } }`

## My notes
- 
