---
tags: [ebm, business-logic, categories]
---
# Route Categories

EBM is the only tenant with categories (`CATEGORY_PATH_TENANTS = ['EBM']` in `utils/helpers.ts`).

| Value | Meaning |
|---|---|
| `all` | every product (default) |
| `core` | core range only |
| `v-added` | value-added range only |

## Rules
- Every EBM screen API takes `?category=`. If it is missing, **`all`** is used (`resolveRouteCategory`).
- Any other value returns **400**: "Invalid category … Allowed values are: all, core, v-added."
- The category picks the data folder: `data/EBM/<city>/<category>/…` (see [[Data Files Layout]]).
- Visits are saved with their `category`, so "visited" checks match on category too (`categoryMatch`).
- The Home daily lock is per category: a shop locked in one category today is not shown in another (see [[Daily Shop Lock]]).

Used by: [[GET Categories Filter]], [[GET Home Details]], [[GET Routes Listing]], [[GET Route Shops Tab]], [[GET Outlet Visit Form]], [[POST Submit Market Visit]].

## My notes
-
