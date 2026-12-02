---
tags: [ebm, business-logic, market-share]
---
# Territory Scoping

Which territories a user can see in Market Share.

| Role | Allowed territories |
|---|---|
| TM | own territory |
| AM / RM | from the `tmg-user-hierarchy` → `tmg-user` lookup (cached **15 min**) |
| ADMIN / SUPER_ADMIN / others | all |

## Rules
- Dropdown = territories in the file **∩** allowed territories.
- Empty result → **403**.
- No `territory` sent → the role's default territory.
- A territory that isn't allowed → **403** "You don't have access to …".

See also [[Roles and Route Scoping]] · Home tile: [[Home Market Share Tile]]
API: [[GET Market Share]]

## My notes
-
