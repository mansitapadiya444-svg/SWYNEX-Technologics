# SWYNEX MIS dashboard

Advanced Excel MIS internship, Task 03. Pivot-based target attainment dashboard for a simulated operations report.

This is a fictional practice case. No live accounts or personal data are used.

## What you turn in

| File | Role |
|---|---|
| MIS-Dashboard.xlsx | The dashboard. Open sheet **MIS_Dashboard** first |
| validation-template.csv | Three tests with expected result, observed result, and evidence |
| inputs/practice-data.csv | Original input, unchanged |
| inputs/data-dictionary.csv | Field meanings |

## Original to output

1. Open `inputs/practice-data.csv` (160 records, 6 fields).
2. Read `inputs/data-dictionary.csv`.
3. The team totals match the Task 02 summary. This dashboard adds target attainment on top of that baseline.
4. Sheet **Data** is the Excel table `PracticeData`. `record_id` and `date` stay text.
5. Formula columns added on that table: `month`, `variance`, `attainment`, `status`, `met_flag`. No blank cell was filled in.
6. Pivot **TeamAttainment** on sheet **Pivot_Attainment** groups by team. Attainment % is the pivot calculated field `actual/target`.
7. Pivot **MonthAttainment** on sheet **Pivot_Month** groups by month.
8. Sheet **MIS_Dashboard** reads both pivots with `GETPIVOTDATA` and shows the KPI tiles, the team table, the month table, and two charts.
9. After any edit to Data: right-click each pivot and choose Refresh.

## What the dashboard shows

| Team | Records | Met | Target | Actual | Variance | Attainment |
|---|---:|---:|---:|---:|---:|---:|
| Operations | 53 | 32 | 7,115 | 7,602 | +487 | 106.8% |
| Sales | 55 | 34 | 7,015 | 8,364 | +1,349 | 119.2% |
| Support | 52 | 34 | 5,926 | 7,378 | +1,452 | 124.5% |
| All teams | 160 | 100 | 20,056 | 23,344 | +3,288 | 116.4% |

Monthly attainment from the month pivot: Jan 122.3%, Feb 119.6%, Mar 102.2%, Apr 121.0%, May 115.6%. Every month is at or above target. March is the closest.

## Assumptions

- Attainment % = total actual ÷ total target. This is the ratio of the sums, not the average of each row's percentage.
- A record is Met when actual is greater than or equal to that record's target.
- Month is `YYYY-MM`, the first 7 characters of the ISO date.
- Teams in the file are Operations, Sales, and Support. Dates run from 2026-01-01 to 2026-05-30.
- Target must be greater than 0. A zero target is reported as Not calculated.

## Limitations

- The source file has no blank cells.
- The empty-input test and the zero-target test use their own tables. They are not added to the 160-row pivot.
- Charts read the dashboard tables, and those tables read the pivots.
- 60 of 160 records missed their own target even though every team total is above 100%.

## Validation

- **T01** Full file. Pivot team totals and attainment match the independent calculation. Pass.
- **T02** Empty table. Expected actual sum is 0. Observed is 0. Pass.
- **T03** Constraint: target must be greater than 0. Observed result is Not calculated, and the raw division shows a divide-by-zero error. Pass.
