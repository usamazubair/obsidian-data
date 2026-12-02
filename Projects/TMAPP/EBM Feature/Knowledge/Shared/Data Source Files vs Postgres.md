---
tags: [ebm, data, shared]
---
# Data Source Files vs Postgres

| Branch / folder | EBM providers read |
|---|---|
| `sa-gtm-backend` (**development**) | the JSON **files** in `data/EBM/...` ([[Data Files Layout]]) |
| worktree `testing` (branch **testing**) | **PostgreSQL** (tenant id 2) via repositories — same responses |

On the Postgres side:
- tables `route`, `route_summary`, `route_block_shop` (Listing / TodoList rows, `listing_pos` / `todo_pos` keep the order), `shop`, `extra_table_path` (market share file, stored as json to keep key order)
- `route_block_shop.details` holds the `shop_details` file
- EBM `group_code` = **territory**, not city; queries filter by `city`

Writes (visits, follow-ups, locks) stay in **MongoDB** either way. [[EBM Collections]]

These notes describe the **development** code.

## My notes
- 
