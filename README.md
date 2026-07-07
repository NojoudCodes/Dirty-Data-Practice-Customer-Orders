# Dirty Data Practice: Customer Orders

A deliberately messy Excel dataset for practicing data cleaning skills — in Excel, Power Query, Python (pandas), SQL, or any tool of choice.

## Why this exists

Most tutorials teach data cleaning on data that's already clean. This repo is the opposite: a synthetic "customer orders" export riddled with the kinds of problems you actually run into with real-world data dumps. Use it to practice spotting issues and writing repeatable cleaning steps, without needing access to (or worrying about privacy issues with) real customer data.

## File

`dirty_customer_orders.xlsx` — ~155 rows, 8 columns, single sheet (`CustomerOrders`).

## Known issues (don't peek if you want the practice to be a real test!)

<details>
<summary>Click to expand the list of planted problems</summary>

- **Inconsistent text casing & whitespace** — names and emails in random UPPER/lower/Title case, with leading/trailing spaces and occasional double-spaces
- **Duplicate records** — exact duplicate rows, plus near-duplicate customers (same person, new `CustomerID`, slightly different formatting)
- **Inconsistent categorical values** — `Country` (`USA` / `US` / `U.S.A.` / `united states`) and `Category` (`Clothing` / `Cloths` / `Apparel`) all represent the same real-world value but are spelled/cased differently
- **Mixed date formats** — `SignupDate` mixes `MM/DD/YYYY`, `YYYY-MM-DD`, `DD-Mon-YYYY`, and spelled-out dates (`March 3, 2022`) in the same column
- **Inconsistent phone formats** — `(555) 123-4567`, `555-123-4567`, `555.123.4567`, `+15551234567`, and bare digits, all mixed together
- **Messy currency values** — `OrderAmount` mixes plain numbers, `$` symbols, thousands separators, `USD` suffixes, parenthesized negatives, blank strings, and the text `"N/A"`
- **Missing data** — blank emails, blank phones, and a handful of fully blank rows
- **Junk row** — a stray repeated header row buried partway through the data (a common artifact of bad exports/concatenated files)

</details>

## Suggested exercises

1. **Standardize text** — trim whitespace, normalize casing on `Name` and `Email`
2. **Deduplicate** — remove exact duplicates, then identify near-duplicate customers
3. **Normalize categories** — map all `Country` and `Category` variants to a single canonical value (lookup table or `SWITCH`/`VLOOKUP`)
4. **Parse dates** — convert the mixed-format `SignupDate` column into a single consistent date type
5. **Clean currency** — strip symbols/text, handle parentheses as negatives, decide how to treat `"N/A"` and blanks, and convert to a numeric type
6. **Handle missing data** — decide on a policy for blank emails/phones and fully blank rows
7. **Remove junk rows** — find and drop the embedded header row

## Regenerating the data

The dataset was generated with a small Python script (`openpyxl`, seeded with `random.seed(42)` for reproducibility). Re-run it to get a fresh file with the same categories of problems but different random values — useful if you want to redo the exercise without memorizing the specific rows.

## Notes

All names, emails, and data in this file are synthetic and randomly generated. No real customer data is included.
