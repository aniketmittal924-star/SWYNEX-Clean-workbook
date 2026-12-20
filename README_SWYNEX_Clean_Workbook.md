# SWYNEX Advanced Excel MIS Internship — Task 01: Clean Workbook

## Deliverables
- `SWYNEX_Clean_Workbook.xlsx` — cleaned data, validation results, data dictionary, and project notes.
- `SWYNEX_Validation_Evidence.csv` — the three validation cases in CSV format.

## Inputs
- `practice-data.csv` — supplied fictional practice input (160 records, 6 fields).
- `data-dictionary.csv` — field definitions and units/examples.
- `validation-template.csv` — supplied three-row validation template.

## Tool and workflow
1. Imported the supplied CSV using pandas.
2. Kept the original field names and record order.
3. Preserved `record_id` and `team` as text.
4. Parsed `date` into a date type; workbook display format is `yyyy-mm-dd`.
5. Converted `target`, `actual`, and `cost` to integer numeric types.
6. Checked missing values, duplicate rows, duplicate IDs, date parsing, and non-negative numeric values.
7. Saved the result in an Excel workbook with `Clean_Data`, `Validation`, `Data_Dictionary`, and `README` sheets.

## Findings on supplied input
- 160 rows and 6 columns.
- 0 missing values.
- 0 duplicate rows.
- 0 duplicate `record_id` values.
- 0 invalid dates.
- `target`, `actual`, and `cost` are numeric integers and contain no negative values.
- No records were removed and no missing values were imputed.

## Assumptions and decisions
- `record_id` is an identifier and remains text.
- `date` values are interpreted as ISO date/time values.
- `target`, `actual`, and `cost` are numeric fields and must be non-negative for validation.
- The supplied data dictionary does not specify currency units for `cost`, upper/lower business thresholds, or whether dates repeating across different records are invalid. These rules were not invented.
- The source file is retained unchanged; the cleaned workbook is a separate output.

## Validation cases
- T01: Normal supplied input — expected to pass; all 160 records passed the documented checks.
- T02: Synthetic missing-date case — expected to be rejected; validator detected a missing required value.
- T03: Synthetic negative-cost case — expected to be rejected; validator detected a negative numeric value.

Synthetic test cases are validation-only and were not written into the clean dataset.

## Limitations
This task standardizes dates and numeric types and applies basic structural checks. It does not infer business meaning, impute missing values, remove outliers, or apply undocumented operational thresholds.
