---
tags: [retail-audit, business-logic]
---
# Bike Number Rule

## On submit
- `resourceBikeNumber` is **required** ([[POST Submit Audit]]).
- Allowed: 3–15 of `A-Z`, `0-9`, space, dash. Saved **upper case** at `responses.resource.bikeNumber`.

## In the cron
The plate read from the motorcycle photo must match it ([[Number Plate Reading]]):
1. Both → upper case, letters and digits only.
2. Pass if they share **at least half of the bike number's characters in a row**.

| Bike number | Plate read | Shared | Result |
|---|---|---|---|
| LER5447 | LER-13A-5447 | 5447 (4 of 7) | ✔ |
| ART4693 | ART-4693 | all | ✔ |
| LEF287 | LEA-9911 | LE (2 of 6) | ✘ |

Fail message: `"Number plate (X) does not match the bike number Y"`.

## My notes
- 
