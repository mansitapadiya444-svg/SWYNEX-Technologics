# SWYNEX refresh and QA guide

Advanced Excel MIS internship, Task 04. Refresh the recurring operations report with new rows and reconcile the control totals.

This is a fictional practice case. No live accounts or personal data are used.

## What you turn in

| File | Role |
|---|---|
| Refresh-QA.xlsx | The refresh workbook. Open sheet **QA_Guide** first |
| validation-template.csv | Three tests with expected result, observed result, and evidence |
| inputs/practice-data.csv | Original baseline, unchanged, 160 rows |
| inputs/refresh-batch-june.csv | Synthetic new rows for this cycle, clearly labeled |
| inputs/data-dictionary.csv | Field meanings |

## Original to output

1. Start from the Task 03 report. Its baseline is `practice-data.csv`: 160 records, target 20,056, actual 23,344, cost 4,359.
2. The supplied file has no later period, so 6 synthetic June rows were added in `refresh-batch-june.csv`. They are labeled and were not written back into the original file.
3. Sheet **Baseline** holds the 160 rows. Sheet **Refresh_Batch** holds RECORD-0161 to RECORD-0166.
4. Power Query **RefreshedReport** appends the batch under the baseline and loads sheet **Report_Data**.
5. Sheet **Control_Totals** checks baseline + new rows against the refreshed report. The difference must be 0.
6. Sheet **Refreshed_Report** shows the updated team attainment from the refreshed rows.
7. Next cycle: replace the rows on Refresh_Batch, then Data > Refresh All, and confirm Overall QA says Pass.

## This cycle

| Control total | Baseline | New rows | Refreshed | Difference |
|---|---:|---:|---:|---:|
| Records | 160 | 6 | 166 | 0 |
| Target | 20,056 | 515 | 20,571 | 0 |
| Actual | 23,344 | 535 | 23,879 | 0 |
| Cost | 4,359 | 103 | 4,462 | 0 |

Refreshed attainment is 116.1% (23,879 / 20,571). The previous report was 116.4% on the 160-row baseline.

New actual by team: Operations +220, Sales +160, Support +155. Each team difference on the control sheet is 0.

Duplicate record ids: 0. Blank teams: 0. Overall QA: Pass.

## How to refresh next time

1. Leave Baseline as the prior issued report.
2. Paste only the new rows into Refresh_Batch. Keep the six field names: record_id, date, team, target, actual, cost.
3. Refresh RefreshedReport.
4. On Control_Totals, Expected must equal Observed and Difference must be 0.
5. Reject any new record_id that already exists in Baseline.
6. If the new file is empty, refresh anyway. The new-row totals stay 0 and the report stays at the baseline.
7. Do not fill blank cells. A blank team fails the blank-team check.

## Assumptions

- Control totals are record count, target, actual, and cost, overall and by team.
- Attainment is total actual divided by total target.
- record_id is text and must be unique across the baseline and the new rows.
- Dates stay as text in ISO form.
- The June rows are synthetic practice rows created for this refresh.

## Limitations

- The original practice file stops on 2026-05-30, so the June batch is not source data.
- The empty-batch test and the duplicate-id test sit on the Validation sheet. They are not part of Refresh_Batch.
- A duplicate is rejected by the QA rule. It is not added to the refreshed report.

## Validation

- **T01** Normal refresh. Expected records 166, target 20,571, actual 23,879, cost 4,462. Observed matches. Difference is 0. Pass.
- **T02** Empty batch. New actual is 0, so the refreshed actual stays at the baseline. Pass.
- **T03** RECORD-0001 is sent again. The rule returns Reject - duplicate record_id. That row is not in the refreshed totals. Pass.
