---
tags: [ebm, api]
method: POST
path: /survey/form-missed-submit
---
# POST Mark Visit Missed

`POST /survey/form-missed-submit` — JSON.

**Purpose:** record that the shop was **not** visited (e.g. closed). No checklist.

## Body
```json
{ "city": "lahore", "category": "all", "routeCode": "R123", "shopCode": "S456",
  "conductedAt": "2026-12-02T10:30:00Z", "startedAt": "2026-12-02T10:25:00Z",
  "dueDate": "2026-12-04" }
```
`city`, `routeCode`, `shopCode`, `conductedAt` required. `dueDate` optional.

## Logic
1. EBM only; validate fields.
2. Same user + shop + route + city + category + exact `conductedAt` already marked missed → 400 `"This visit has already been marked as missed"`.
3. Insert `type: "ebm-outlet-survey-missed"`, `surveyMissed: true`.
4. `dueDate` given → it also becomes a follow-up: `formData.type = "follow-up"`, `dueType = "due-shop-close"` (shown as **Missed**). [[Follow-up Buckets and Types]]

## Response
`{ "message": "Missed visit recorded", "submissionId": "..." }`

A missed visit counts as "handled today" on Home, but **not** as visited on the Shops tab. [[Visit Types and Visited Rule]]

## My notes
- 
