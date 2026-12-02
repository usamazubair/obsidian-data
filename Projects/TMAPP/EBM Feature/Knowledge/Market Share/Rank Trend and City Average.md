---
tags: [ebm, business-logic, market-share]
---
# Rank, Trend and City Average

Data: `ms_stats_all.json` per city (see [[Data Files Layout]]).

## Month
Keys are `MM-YY`. Fallback month: `09-26`.

## Share
`market_share_volume_pct` — **green** if ≥ `benchmark_share_volume_pct`, else **red**.

## Rank
City-wide, highest share = rank 1. Previous-month rank change: a **lower** number is better.

## City average
- Average of all territories, rounded to 2 decimals.
- "vs average" uses `truncate1` (cut, not rounded, to 1 decimal).
- The displayed average is rounded.
- Insight text: **above / below / in line with** the city average.

## Trend
Up to the last **4 months**, as whole numbers.

> Known: segment default `biscuit` vs folder `biscut`; July average 66.99 vs 67.00 — see [[Known Issues]].

API: [[GET Market Share]]

## My notes
-
