---
tags: [ebm, business-logic, outlet-visit]
---
# Visit Types and Visited Rule

Visits live in `tmg-shop-submission` ([[EBM Collections]]):

| `type` | Written by |
|---|---|
| `ebm-outlet-survey` | [[POST Submit Outlet Visit]] |
| `ebm-outlet-survey-missed` | [[POST Mark Visit Missed]] |
| none | [[POST Submit Market Visit]] (generic submit) |

## Which type counts where
| Place | Counts as visited |
|---|---|
| Home daily list ([[Daily Shop Lock]]) | **both** outlet survey and missed |
| Route Shops tab ([[Shop Filters and Sorting]]) | only `ebm-outlet-survey` |
| Shop last visit, Submitted list ([[GET Submitted Visits]]) | only `ebm-outlet-survey` |
| Closing a follow-up ([[Follow-up Lifecycle]]) | an outlet survey or another follow-up |

## My notes
-
