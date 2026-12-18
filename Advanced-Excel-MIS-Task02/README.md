# SWYNEX formula and power query

Advanced Excel MIS internship, Task 02. Summarize `practice-data.csv` by team with SUMIFS and Power Query.

This is a fictional practice case. No live accounts or personal data are used.

## What you turn in

| File | Role |
|---|---|
| `Formula-Workbook.xlsx` | Formula workbook: data, SUMIFS, Power Query, validation, workflow |
| `validation-template.csv` | Three tests with expected result, observed result, and evidence |
| `inputs/practice-data.csv` | Original input, unchanged |
| `inputs/data-dictionary.csv` | Field meanings |

## Original to output

1. Open `inputs/practice-data.csv` (160 records, 6 fields).
2. Read `inputs/data-dictionary.csv` for field names and units.
3. Sheet **Data** is an Excel table named `PracticeData`. `record_id` and `date` are text, copied as they appear in the CSV. `target`, `actual`, and `cost` are numbers.
4. Sheet **SUMIFS_Summary** totals each team with `COUNTIFS` and `SUMIFS`.
5. Power Query query **TeamSummary** reads `PracticeData`, groups by `team`, and loads sheet **PowerQuery_Summary**.
6. Sheet **Validation** checks those results.
7. Refresh the query with Data > Queries & Connections > TeamSummary > Refresh.

## Result by team

| team | records | target | actual | cost | actual − target |
|---|---:|---:|---:|---:|---:|
| Operations | 53 | 7,115 | 7,602 | 1,449 | 487 |
| Sales | 55 | 7,015 | 8,364 | 1,514 | 1,349 |
| Support | 52 | 5,926 | 7,378 | 1,396 | 1,452 |
| All teams | 160 | 20,056 | 23,344 | 4,359 | 3,288 |

SUMIFS and Power Query show the same totals.

## Assumptions

- The summary is by team only. Dates are not grouped.
- Dates in the CSV are ISO (`YYYY-MM-DD`), matching the data dictionary. They are stored as text so Excel does not shift them.
- `variance_actual_minus_target` = actual sum minus target sum.
- Teams in the file are Operations, Sales, and Support.

## Limitations

- The source file has no blank cells, so no missing values were filled.
- Power Query reads the `PracticeData` table inside the workbook. After a new CSV, paste the rows into `PracticeData` and refresh.
- Tests T02 and T03 use their own small tables. They do not change the 160 source rows.
- `SUMIFS` skips text in a number column. That is why the `N/A` actual is left out of the T03 total.

## Validation

- **T01** Full file. Expected team totals match SUMIFS, and Power Query matches SUMIFS. Pass.
- **T02** Empty table. Expected actual sum is 0. Observed is 0. Pass.
- **T03** Constraint: `actual` must be a number. One cell is the text `N/A`. Expected Operations actual is 10. Observed is 10. Pass.
