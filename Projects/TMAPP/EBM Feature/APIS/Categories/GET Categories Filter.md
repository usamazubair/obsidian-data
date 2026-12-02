---
tags: [ebm, api]
method: GET
path: /categories/filter
---
# GET Categories Filter

`GET /categories/filter` — no params.

**Purpose:** the category chips the app shows (All / Core / Value-Added).

## Logic
1. Tenant must be EBM → else 400 `"User should be EBM user"`.
2. Returns a fixed list (not from the database).

## Response
```json
{ "message": "Success Categories", "isSuccessfull": true,
  "categories": [
    { "id": 1, "name": "All", "slug": "all" },
    { "id": 2, "name": "Core", "slug": "core" },
    { "id": 3, "name": "Value-Added", "slug": "v-added" } ] }
```
Send `slug` as `?category=` on every other API. [[Route Categories]]

## My notes
- 
