---
tags: [ebm, business-logic, shared]
---
# Distance Rule

- The app may send `latitude` + `longitude`. Used only if both are numbers in range (−90..90, −180..180).
- Distance = straight line in **km** (turf), rounded to 2 decimals, `distance_label: "1.23 km"`.
- A shop with a missing or bad location gets `distance_km: null` and goes **to the end** of a distance sort.
- No user location → no distances; lists keep their default order.
- A **route's** distance = its **nearest TodoList shop** (a route has no location of its own).

Used by [[GET Home Details]], [[GET Routes Listing]], [[GET Route Shops Tab]], [[GET Route Map Tab]].

## My notes
- 
