---
tags: [ebm, api]
method: GET
path: /survey/submitted/form/all
---
# GET Submitted Visits

`GET /survey/submitted/form/all?shopId=&routeId=&startDate=&endDate=`

**Purpose:** this user's completed visits (history).

## Logic
1. EBM only.
2. Query `tmg-shop-submission`: this user, `type: "ebm-outlet-survey"` (missed visits are **not** included).
3. Optional `shopId`, `routeId` (independent).
4. Optional `startDate` (from 00:00) / `endDate` (to 23:59:59.999); bad date → 400.
5. Newest first. No paging.

## Response
`{ count, submissions: [...] }` — the raw documents.

## My notes
- 
