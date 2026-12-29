# Dataset Documentation

## Source and Coverage

| Property | Verified detail |
|---|---|
| Workbook | [`../Dataset/Personal_Finance_Expense_Analysis_Dataset.xlsx`](../Dataset/Personal_Finance_Expense_Analysis_Dataset.xlsx) |
| Source description | The workbook's `Read_Me` sheet describes it as a 100% synthetic, fictional educational/portfolio dataset |
| Currency | Indian Rupees (INR) |
| Coverage | 1 January 2023–31 December 2025 (36 months), as stated in `Read_Me` and verified against `Transactions.TransactionDate` |
| Workbook worksheets | 8 |
| PBIX | [`../PowerBI/Personal_Finance_Expense_Analysis_Premium_Light.pbix`](../PowerBI/Personal_Finance_Expense_Analysis_Premium_Light.pbix) |

Counts below are data rows excluding headers. The five analytical data worksheets have Excel tables; the `Transactions` row count refers to the table range `A1:T22130`, not cells outside that range.

| Worksheet | Data rows | Columns | Description |
|---|---:|---:|---|
| `tblTransactions` | 60 | 2 | Category-level `RecordCount` summary |
| `Transactions` | 22,129 | 20 | Transaction fact records |
| `Categories` | 29 | 6 | Category definitions and classifications |
| `Accounts` | 9 | 6 | Account attributes and opening balances |
| `Monthly_Budgets` | 720 | 9 | Monthly planned amounts by category |
| `Financial_Goals` | 12 | 8 | Goal targets, savings-to-date, dates, and statuses |
| `Data_Dictionary` | 49 | 5 | Field descriptions, suggested types, and example values |
| `Read_Me` | 22 | 2 | Dataset notes, validation summary, and suggested workflows |

The report model contains **22,133 rows** in its `Transactions` table, four more than the workbook table. This discrepancy is verified but unexplained; do not assume that PBIX and workbook totals reconcile.

## Worksheet Schemas

The meanings and suggested types below are taken from the workbook's `Data_Dictionary`. They describe the documented schema; raw source storage contains exceptions described in [Data Quality and Limitations](#data-quality-and-limitations).

### `Transactions` — 20 columns

| Column | Meaning | Suggested type |
|---|---|---|
| `TransactionID` | Transaction identifier; the dictionary notes that intentional duplicates share an ID | Text (PK) |
| `TransactionDate` | Date the transaction occurred | Date |
| `Description` | Short transaction narrative | Text |
| `TransactionType` | `Income`, `Expense`, `Transfer`, or `Refund` | Text |
| `Category` | Primary category associated with the Categories master | Text (FK) |
| `SubCategory` | More granular category; source notes intentional blanks | Text |
| `Merchant` | Vendor or counterparty name | Text |
| `AccountID` | Account identifier referencing Accounts | Text (FK) |
| `PaymentMethod` | Payment mode | Text |
| `AmountINR` | Transaction amount in INR | Decimal / Currency |
| `Currency` | Currency code; workbook notes INR throughout | Text |
| `IsRecurring` | Recurring transaction flag (`Yes`/`No`) | Text |
| `RecurringFrequency` | Recurrence interval | Text |
| `TransactionStatus` | `Completed`, `Pending`, or `Cancelled` settlement status | Text |
| `Notes` | Optional free-text note | Text |
| `Month` | Numeric month | Integer |
| `MonthName` | Month name | Text |
| `Year` | Calendar year | Integer |
| `Quarter` | Calendar quarter | Text |
| `YearMonth` | Year-month grouping/sort key | Text |

### `Categories` — 6 columns

| Column | Meaning | Suggested type |
|---|---|---|
| `CategoryID` | Category master identifier | Text (PK) |
| `Category` | Canonical category name | Text |
| `TransactionType` | Associated transaction type | Text |
| `ParentCategory` | Higher-level reporting group | Text |
| `ExpenseNature` | Fixed, variable, income, transfer, or adjustment classification | Text |
| `Description` | Category definition | Text |

### `Accounts` — 6 columns

| Column | Meaning | Suggested type |
|---|---|---|
| `AccountID` | Account identifier | Text (PK) |
| `AccountName` | Descriptive account name | Text |
| `AccountType` | Account classification | Text |
| `Institution` | Institution name; the workbook describes institutions as fictional | Text |
| `OpeningBalanceINR` | Balance as of 2023-01-01; negative values represent credit-card dues | Decimal / Currency |
| `AccountStatus` | Active/inactive account status | Text |

### `Monthly_Budgets` — 9 columns

| Column | Meaning | Suggested type |
|---|---|---|
| `BudgetID` | Monthly budget row identifier | Text (PK) |
| `BudgetMonth` | Year-month key (`YYYY-MM`) | Text |
| `Year` | Calendar year | Integer |
| `MonthNumber` | Month number | Integer |
| `MonthName` | Month name | Text |
| `CategoryID` | Category identifier | Text (FK) |
| `Category` | Expense category name | Text |
| `BudgetAmountINR` | Planned monthly amount in INR | Decimal / Currency |
| `Currency` | Currency code; workbook notes INR throughout | Text |

### `Financial_Goals` — 8 columns

| Column | Meaning | Suggested type |
|---|---|---|
| `GoalID` | Goal identifier | Text (PK) |
| `GoalName` | Savings/investment goal name | Text |
| `GoalType` | Goal classification | Text |
| `TargetAmountINR` | Target amount in INR | Decimal / Currency |
| `CurrentSavedINR` | Amount saved toward the goal | Decimal / Currency |
| `StartDate` | Goal start date | Date |
| `TargetDate` | Target completion date | Date |
| `GoalStatus` | `In Progress` or `Completed` | Text |

### Supporting worksheets

| Worksheet | Columns and types | Role |
|---|---|---|
| `tblTransactions` | `Category` (text), `RecordCount` (integer) | Category/count summary; its 60 rows are not the transaction fact table |
| `Data_Dictionary` | `Sheet Name` (text), `Column Name` (text), `Description` (text), `Suggested Data Type` (text), `Example Value` (text) | Documents the five analytical worksheet schemas |
| `Read_Me` | `SECTION` (text), `DETAILS` (text) | Dataset description, rules, quality notes, and validation information |

## Important Dimensions and Measures

- **Transaction dimensions:** date, transaction type/status, category/subcategory, merchant, account, payment method, recurring attributes, and currency.
- **Budget dimensions:** budget month, year/month, and category.
- **Goal dimensions:** goal name/type, start/target date, and status.
- **Numeric fields:** `AmountINR`, `OpeningBalanceINR`, `BudgetAmountINR`, `TargetAmountINR`, and `CurrentSavedINR`.
- **Derived calendar fields:** `Month`, `MonthName`, `Year`, `Quarter`, and `YearMonth` are present in `Transactions`.

## Data Quality and Limitations

The workbook's `Read_Me` and `Data_Dictionary` identify these source characteristics; the key counts below were cross-checked against the defined `Transactions` table:

- 22,129 transaction rows and 22,052 distinct nonblank `TransactionID` values; the workbook reports 77 duplicate-ID rows. The dictionary says repeated IDs can be intentional, while the `Read_Me` also suggests removing duplicates. Confirm ID semantics before deduplicating.
- 68 excess exact full-row copies were found when comparing all 20 fields in the Excel transaction table.
- 331 blank `Merchant` values, 265 blank `SubCategory` values, and 21,758 blank `Notes` values. The workbook describes `SubCategory` and `Notes` blanks as intentional/optional; missing merchants are flagged in `Read_Me`.
- 66 `AmountINR` cells are stored as currency text and 55 `TransactionDate` cells as `DD/MM/YYYY` text; the other populated cells use numeric Excel storage.
- The workbook notes approximately 0.8% category capitalization inconsistency and approximately 0.8% leading/trailing whitespace in merchant values.
- A lone non-table cell exists below the defined `Transactions` table range; it is excluded from the 22,129-row count.
- The PBIX model stores 22,133 transaction rows. The four-row difference from the workbook table is unresolved.
- The `Transactions`/`Categories` data includes formatting noise. A many-to-one category relationship exists in the PBIX; unmatched category values were not separately measured here.
- This is synthetic data, not a representative sample of actual household finances. The workbook describes institutions and personal/merchant details as fictional.

The model's imported types differ from some raw Excel storage types. For observed model types and relationship details, see [Data Model](Data-Model.md); exact Power Query transformation steps were not available in the PBIX metadata.
