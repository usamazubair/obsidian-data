---
tags: [ebm, api]
method: GET
path: /home/details/follow-up
---
# GET Home Follow-ups

`GET /home/details/follow-up?city=lahore&category=all&filter=All&date=2026-12-02`

**Purpose:** the Follow-ups screen — every open follow-up this user logged, as cards.

## Params
| Param | | |
|---|---|---|
| city | required | |
| category | optional | `all` default |
| filter | optional | `All` / `Overdue` / `Today` / `Upcoming` |
| date | optional | only follow-ups due that day (pushed into the query) |

## Logic
1. EBM only; `city` required; bad `filter` or `date` → 400.
2. Find `tmg-shop-submission` with `formData.type: "follow-up"`, this user, city, category (and `dueDate` in the day when `date` is given), sorted by due date.
3. Keep only follow-ups that are still the **newest visit** to their shop. [[Follow-up Lifecycle]]
4. For each: read `shop_details/<shop>.json` (name, distributor, location, issue count).
5. Work out bucket, status tag, due type and footer. [[Follow-up Buckets and Types]]
6. Chip counts (All, Call, Visit, Missed, Overdue, Today, Upcoming) from the full list.
7. Return one list ordered **overdue → today → upcoming**, narrowed by `filter`.

## Response
`city`, `category`, `date`, `filter`, `filters[]`, `title`/`description` (only when empty: "No follow-ups right now"), `shop_details[]`:
`submissionId, shopId, routeId, shopName, distributor_code, distributor_name, co_ordinates, total_issues, phone_number, dueDate, dueBadge {weekday, day, month}, dueType, dueStatus (Call/Visit/Missed), bucket, statusTag, status[] {label, colors, comment}, footerLabel`.

## My notes
- 
