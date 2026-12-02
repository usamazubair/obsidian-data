---
tags: [retail-audit, business-logic]
---
# Licence Name Rule

Is the payroll name on the licence card? General rule, no special names.

1. Split the payroll name into words: `[muhammad, aqib]`
2. Split the card text into words.
3. **Every payroll word** must be found in some card word:
   - at least **half its letters in a row** (rounded up, min 2)
   - a 1-letter word (initial) must match exactly
4. Order doesn't matter. Extra words on the card are fine.

| Payroll | Card | Result |
|---|---|---|
| Mubeen Ashraf | Muhammad Mubeen Ashraf | ✔ |
| Muhammad Aqib | Muhammad Aqi Sae | ✔ (aqi = 3 of 4) |
| Ashraf | Ahsraf | ✔ (raf = 3 of 6) |
| Muhammad Aqib Saeed | Muhammad Aqi | ✘ (no Saeed) |

Needed letters: Muhammad (8) → 4, Aqib (4) → 2, Saeed (5) → 3.

Used by [[POST Validate Licence]]. Text from [[Licence Reading]].

## My notes
- 
