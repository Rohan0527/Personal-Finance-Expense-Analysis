# Dashboard Pages and Analytical Capabilities

The page names, visuals, measures, bindings, and slicers below were checked against the PBIX report definition and the three supplied screenshots. Descriptions explain what each visual can be used to examine; they do not assert unverified financial conclusions.

## 1. Financial Overview

Screenshot: [`../Dashboard-Screenshots/Financial_Overview.png`](../Dashboard-Screenshots/Financial_Overview.png)

### KPI cards

| Visual | Measure | Analytical purpose |
|---|---|---|
| Total Income | `Total Income` | Shows completed income under the measure's filters |
| Total Expenses | `Total Expenses` | Shows completed expenses |
| Net Savings | `Net Savings` | Shows income minus expenses plus completed refunds |
| Savings Rate | `Savings Rate` | Shows net savings divided by income, with zero returned when income is zero |
| Total Transactions | `Total Transactions` | Counts completed transaction rows of all types |

### Charts

| Visual | Fields/measures | Analytical purpose |
|---|---|---|
| Income vs Expenses | `Total Income` and `Total Expenses` by the transaction date hierarchy's year | Compare completed income and expenses across years |
| Expenses by Category | `Total Expenses` by `Transactions.Category` | Examine the distribution of completed expenses across categories |
| Top 10 Spending Merchants | `Total Expenses` by `Transactions.Merchant`; visual has a Top N filter of 10 | Rank merchants by expense amount |
| Expenses by Payment Method | `Total Expenses` by `Transactions.PaymentMethod` | Compare expense amounts by payment mode |

### Slicers

The page contains slicers for **Transaction Date**, **Category**, **Payment method**, and **Account**. Use these to constrain the overview's report context. The PBIX definition does not show slicer visuals on the other two pages.

## 2. Budget & Financial Goals

Screenshot: [`../Dashboard-Screenshots/Budget and Financial Goals .png`](../Dashboard-Screenshots/Budget%20and%20Financial%20Goals%20.png)

### KPI cards

| Visual | Measure | Analytical purpose |
|---|---|---|
| Total Budget | `Total Budget` | Sums budget amounts in the current filter context |
| Actual Expense | `Actual Expense` (`Total Expenses`) | Shows completed expenses in the current filter context |
| Goal Progress % | `Goal Progress %` | Shows saved amount divided by target amount |
| Remaining Goal Amount | `Remaining Goal Amount` | Shows target amount less current savings |

### Charts

| Visual | Fields/measures | Analytical purpose |
|---|---|---|
| Budget vs Actual Expense by Month | `Total Budget` and `Actual Expense` by `Monthly_Budgets.MonthName` | Intended to compare budget and completed expense by month name |
| Financial Goals Progress | `Goal Progress %` by `Financial_Goals.GoalName` | Compare progress ratios across goals |
| Goal Status Distribution | Count of `Financial_Goals.GoalID` by `GoalStatus` | Show the count distribution of goals by status |

### Interpretation caveat

The month chart uses `MonthName` without year. In the PBIX model, `Monthly_Budgets.BudgetMonth` and `Transactions.TransactionDate` connect to separate automatically generated local date tables; there is no shared date dimension relating the budget and transaction periods. As a result, a month selection on this chart is not guaranteed to filter actual expenses to the corresponding month. The supplied screenshot also shows month names in alphabetical order and the actual-expense bar repeated across month labels. Treat this visual as a model/report limitation, not a verified monthly budget variance.

No dedicated slicer visuals are present on this page in the extracted report definition.

## 3. Transaction Analysis

Screenshot: [`../Dashboard-Screenshots/Transaction_Analysis.png`](../Dashboard-Screenshots/Transaction_Analysis.png)

| Visual | Fields/measures | Analytical purpose |
|---|---|---|
| Transaction Type Distribution | Count of non-null `Transactions.TransactionID` by `TransactionType` | Compare record counts by transaction type; this visual is a count distribution, not an amount distribution |
| Payment Status Distribution | Count of non-null `Transactions.TransactionID` by `TransactionStatus` | Compare record counts by settlement status |
| Expenses by Account | `Total Expenses` by `Accounts.AccountName` | Compare completed expense amounts by account |
| Spending Trend | `Total Expenses` by the `Transactions.TransactionDate` date hierarchy | Inspect completed expenses over time at the displayed date-hierarchy level |
| Top 10 Spending Categories | `Total Expenses` by `Transactions.Category`; visual has a Top N filter of 10 | Rank categories by completed expense amount |

No dedicated slicer visuals are present on this page in the extracted report definition.

## Findings and Limits

The screenshots show the visuals and default rendered values, but this documentation does not report numeric financial findings. The workbook is synthetic; moreover, the PBIX contains four more transaction rows than the workbook's defined transaction table, and the month-level budget/actual comparison has the date-model limitation described above. Use the report to inspect its calculations, not as evidence about real personal finances.
