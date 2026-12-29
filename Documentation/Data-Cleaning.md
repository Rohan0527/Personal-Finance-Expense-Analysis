# Data Cleaning and Quality

## Evidence Reviewed

This review used the raw `Transactions` table in [`../Dataset/Personal_Finance_Expense_Analysis_Dataset.xlsx`](../Dataset/Personal_Finance_Expense_Analysis_Dataset.xlsx), the workbook's `Read_Me` and `Data_Dictionary`, and the imported tables in [`../PowerBI/Personal_Finance_Expense_Analysis_Premium_Light.pbix`](../PowerBI/Personal_Finance_Expense_Analysis_Premium_Light.pbix).

The PBIX exposes its model and report definitions, but no Power Query (M) query definitions were available through the PBIX package inspection. Therefore, this document distinguishes source issues and final model types from transformations whose steps cannot be verified.

## Source Data-Quality Findings

Counts are based on the 22,129 data rows in the defined Excel `Transactions` table unless otherwise noted.

| Finding | Evidence |
|---|---|
| Repeated transaction IDs | 22,052 distinct nonblank IDs for 22,129 rows; the workbook reports 77 duplicate-ID rows. Its dictionary says repeated IDs may be intentional, while its `Read_Me` suggests removing duplicate IDs. Do not deduplicate without resolving this semantic conflict. |
| Exact repeated records | 68 excess copies when comparing all 20 fields across the transaction table |
| Missing merchant | 331 blank values; flagged by the workbook as a quality issue |
| Missing subcategory | 265 blank values; the dictionary describes some blanks as intentional |
| Blank notes | 21,758 blank values; notes are documented as optional |
| Mixed transaction-date storage | 55 values are text in `DD/MM/YYYY` format; other populated values are numeric Excel date serials |
| Mixed amount storage | 66 `AmountINR` values are currency text; other populated values are numeric |
| Text standardization | Workbook notes approximately 0.8% inconsistent category capitalization and approximately 0.8% leading/trailing merchant whitespace |
| Out-of-table cell | A lone populated cell appears beyond the defined Excel table range and is not included in its 22,129 records |
| Workbook/model row-count difference | The PBIX `Transactions` table has 22,133 rows, four more than the Excel table; the cause is not available in the inspected query metadata |

## What Is Verifiable in the PBIX

The PBIX model stores `Transactions.TransactionDate` as a date/time column and `Transactions.AmountINR` as a floating-point numeric column. It stores `Transactions.YearMonth` and `Monthly_Budgets.BudgetMonth` as date/time values, although the workbook dictionary describes those source fields as text keys. These are verified model storage types, but they do not reveal which Power Query steps, source conversions, or refresh operations produced them.

No Power Query transformation sequence, row-removal step, text-trimming step, category-standardization step, duplicate-removal step, or before/after reconciliation could be verified from the PBIX package. Accordingly, none is claimed as a performed cleaning operation.

## Before-and-After Validation

The workbook provides raw issue counts, and the PBIX exposes final model row counts and data types. The model contains four more transaction rows than the workbook table, so the two deliverables do not currently reconcile. No row-level lineage or transformation log was available to attribute that difference or to validate before-and-after counts for the mixed-type values.

## Recommended Validation Before Reuse

1. Reconcile the 22,129 source-table rows with the 22,133 PBIX model rows.
2. Resolve whether repeated transaction IDs represent legitimate separate events or duplicate records before any deduplication.
3. Confirm date parsing, currency-text conversion, category matching, and merchant trimming against the intended source values.
4. Compare row counts, missing-value counts, and key uniqueness before and after each documented transformation.
5. Preserve the source workbook unchanged and record any transformation evidence from an accessible Power Query project or refresh log.
