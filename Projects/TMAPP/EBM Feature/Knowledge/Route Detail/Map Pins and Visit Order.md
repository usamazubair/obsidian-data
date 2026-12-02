---
tags: [ebm, business-logic, route-detail]
---
# Map Pins and Visit Order

## Pin colour
The shop's **worst** issue: Stocked Out > Stockout Soon > Assortment > Productivity. **Green** when none ([[Shop Issue Flags]]).

## Valid location
Only coordinates inside the Pakistan box are used:
- lat **23.5 – 37.2**
- lng **60.8 – 77.9**

## Visit order
Greedy **nearest-neighbour walk** starting from the user's location: go to the nearest unvisited shop, then the nearest from there, and so on. Pins are numbered in that order. `totalDistanceKm` is the sum of the legs ([[Distance Rule]]).

## No user location
Shops keep the list order and `totalDistanceKm` is `null`.

API: [[GET Route Map Tab]]

## My notes
-
