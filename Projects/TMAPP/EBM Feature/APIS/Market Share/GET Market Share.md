---
tags: [ebm, api]
method: GET
path: /visits/market-share
---
# GET Market Share

`GET /visits/market-share?city=karachi&category=all&segment=biscuit&scope=all&territory=&month=10&year=2026`

**Purpose:** the Market Share screen — a territory's volume share, rank among TMs, vs city average and 4-month trend.

## Params
| Param | | |
|---|---|---|
| city | required | |
| category | optional | `all` |
| segment | optional | `biscuit` |
| scope | optional | `all` |
| territory | optional | default per role. [[Territory Scoping]] |
| month + year | optional | numeric (10, 2026); default latest month in the file |

## Logic
1. EBM only; `city` required.
2. Read `market_share/<segment>/all/all/<scope>/monthly/ms_stats_monthly_<scope>.json` and, in parallel, the territories this user may see. [[Territory Scoping]]
3. File missing / empty / territory or month not in it → **200** with `marketShare: null` and `"No market share data yet"`.
4. Requested territory not allowed → 403.
5. Compute share, colour vs benchmark, rank, previous rank, city average, change and trend. [[Rank Trend and City Average]]

## Response
`greeting`, `territory`, `territories[]`, `segment`, `month` (`MM-YY`), `months[]`, `title`, `description`, `marketShare { territoryMarketShare, rankAmongTMs, vsCityAverage, trend, insight }`.

## My notes
- 
