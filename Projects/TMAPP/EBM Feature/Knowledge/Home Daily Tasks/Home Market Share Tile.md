---
tags: [ebm, business-logic, home, market-share]
---
# Home Market Share Tile

Reads the same market share file as [[GET Market Share]].

| Role | Value shown |
|---|---|
| TM | own territory |
| AM / RM | average over their territories; if they have none → dummy |
| ADMIN / others | average over all territories |

## Change label
Latest month vs the previous month:
- "+X pts" / "-X pts"
- "No change vs last month"

## Dummy
`44` with "+2.1 pts vs Q1" — shown when no territory is found.

Territories: [[Territory Scoping]] · Months: [[Rank Trend and City Average]]
API: [[GET Home Details]]

## My notes
-
