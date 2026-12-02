---
tags: [retail-audit, business-logic]
---
# Typed Name Match

The TM types the person's name; it must match the **payroll name**.

- Compare after: lower case, only letters and digits, spaces collapsed.
- `"Malik  Qadeer."` = `"malik qadeer"` ✔
- App shows `matches` / `not_matches` text from [[GET Picker]].
- Server checks again on [[POST Submit Audit]] → `"Name does not match payroll name. Please re-enter."`

This is strict. The licence name check is looser: [[Licence Name Rule]].

## My notes
- 
