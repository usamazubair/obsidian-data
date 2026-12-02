# 📄 FILE: Logic/Licence Validation.md

---
tags: [retail-audit, logic]
---
# Licence Validation

Runs in [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/APIS/API Validate Licence]]. OCR = EasyOCR (local server, port 5055).

## Order
1. **Card kind.** Read from the photo. Must match the answer in `responses`: Yes = driving licence, Learner = learner permit. Wrong kind → error.
2. **Name.** Every word of the payroll name must be on the card.
   - A word matches if a card word shares at least half its letters in a row (min 2).
   - 1-letter words must appear exactly.
   - Extra words on the card are fine.
   - Payroll `Mubeen Ashraf`, card `Muhammad Mubeen Ashraf` → pass.
   - Payroll `Muhammad Aqib`, card `Muhammad Aqi Sae` → pass (Aqi has 3 of 4).
3. **Expiry.** Must not be expired.
   - Learner with no expiry date: issue date + 6 months (Punjab, KPK, Balochistan) or + 1 year (Sindh).
   - Date unreadable → asks to retake.

## Token
- Pass returns `licenceToken`, valid **2 hours**.
- Tied to this TM and this payroll name. [[Projects/TMAPP/UnileverFeatures/Retail Audit Feature/Knowledge/Submit Checks]] rejects it for anyone else.

## My notes
- 