#  Task 1: Clean Workbook

**Project:** Operations reporting (simulated)
**Data note:** All data is **synthetic (fictional practice data)**. It contains no real student or customer records, passwords or API keys. No outside data was used.

## Files in this repo
| File | Type | Description |
|---|---|---|
| `practice-data.csv` | Input | Supplied data: 160 rows (record_id, date, team, target, actual, cost) |
| `data-dictionary.csv` | Input | Supplied field descriptions |
| `validation-template.csv` | Input | Supplied template for the validation cases |
| `SWYNEX-Clean-workbook.xlsx` | **Output** | The clean workbook |
| `README.md` | Report | This file |

## Tools used
- Microsoft Excel, to open and review the workbook and its formulas.
- Python (pandas and openpyxl) to import the CSV and build the workbook. LibreOffice was used to recalculate and check that formulas have no errors.

## How to reproduce
1. Open `practice-data.csv` and check the data (blanks, duplicates, negatives, dates).
2. Import it into Excel. Convert `date` from text (YYYY-MM-DD) to real dates, keep `record_id` as text, and keep `target`, `actual` and `cost` as whole numbers.
3. Sort by `date`, then `record_id`.
4. Add the formula columns (variance, variance %, month, status) and the rules on the `Rules` sheet.
5. Fill in the validation cases and check each one against the evidence.
Or simply open `SWYNEX-Clean-workbook.xlsx`, where all of this is already done. The original data is preserved on the `Raw_Data` sheet.

## What I did
1. Checked the data for blanks, duplicate IDs, negative values and date problems.
2. Built a cleaned sheet (`Clean_Data`): CSV imported, dates standardized to real Excel dates, numbers stored as numeric types, `record_id` kept as text (as the data dictionary says), sorted by date.
3. Added variance, variance %, month and a status column, all as formulas.
4. Logged every decision and assumption in `Change_Log`.
5. Filled in the validation template (`Validation`) using formulas, and tested the checks with made-up rows in `Test_Cases`.
6. Added a `Summary` by team and by month. The untouched original data is kept in `Raw_Data`.

## Workbook sheets
| Sheet | Purpose |
|---|---|
| Clean_Data | Cleaned records with calculated columns |
| Change_Log | Decisions, assumptions, limitations |
| Validation | Tests T01–T03 (plus two extra checks) |
| Test_Cases | Made-up rows that prove the checks work |
| Summary | Totals by team and month |
| Rules | Assumed valid date window and minimum value |
| Raw_Data | Original data, unchanged |

## Key findings
- 160 rows in, 160 rows out. No blanks, duplicates or negative values were found.
- Records RECORD-0151 to RECORD-0160 have dates that restart in January after RECORD-0150 (30 May). I kept them because they have unique IDs and different values, and marked them in `source_note`.
- Large gaps between target and actual are real data, so I kept them and made them visible with variance columns.

## Validation results
| Test | Check | Result |
|---|---|---|
| T01 Normal input | 160 rows in = 160 rows out | PASS |
| T02 Missing input | 3 test rows with blanks are flagged, not filled with 0 | PASS |
| T03 Constraint violation | Duplicate ID, negative cost and out-of-range date are flagged | PASS |
| T04 (extra) | Total of `actual` is unchanged (23,344) | PASS |
| T05 (extra) | No real rows are flagged | PASS |

## Limitations
- The data is fictional practice data.
- I can't confirm whether RECORD-0151 to 0160 are genuine late entries.
- The data dictionary gives no units, so none were assumed.
- The valid date window (2026) and minimum value (0) on the `Rules` sheet are my assumptions, not supplied rules.
