---
tags: [ebm, cron, job]
---
# Process Files Job

`POST /jobs/process-files` → queues `processFiles` on Bull queue `process-files-queue` (concurrency 1). `GET /jobs/:jobId/status` reads its state.

## Today
- The endpoint always queues **UNILEVER**.
- Every step inside the worker is **commented out** (sync shops to `tmg-shop-master`, route red flags, routes, hierarchy, tenants). So it does nothing.

## EBM relevance
`jobs.service.ts#getRouteCategoryDirs` knows the EBM folder layout:
- new: `data/EBM/<city>/<category>/routes`
- old: `data/EBM/<city>/routes` → treated as category `all`

So if the steps are switched back on, EBM cities in either layout work. [[Data Files Layout]]

## My notes
- 
