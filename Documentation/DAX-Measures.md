# DAX Measures

All ten measures below were extracted from the PBIX semantic model. Each is stored under the `Accounts` table. Formulas are transcribed without changing their DAX expressions.

## `Total Income`

```DAX
CALCULATE(
    SUM(Transactions[AmountINR]),
    Transactions[TransactionType] = "Income",
    Transactions[TransactionStatus] = "Completed"
)
```

Sums transaction amounts classified as income and completed. Other transaction types and non-completed statuses are excluded by the measure filters.

## `Total Expenses`

```DAX
CALCULATE(
    SUM(Transactions[AmountINR]),
    Transactions[TransactionType] = "Expense",
    Transactions[TransactionStatus] = "Completed"
)
```

Sums completed expense transaction amounts. This is the expense basis used by `Actual Expense`, merchant/category/account spending visuals, and `Net Savings`.

## `Total Refunds`

```DAX
CALCULATE(
    SUM(Transactions[AmountINR]),
    Transactions[TransactionType] = "Refund",
    Transactions[TransactionStatus] = "Completed"
)
```

Sums completed transactions classified as refunds, separately from income and expenses.

## `Net Savings`

```DAX
[Total Income] - [Total Expenses] + [Total Refunds]
```

Calculates completed income minus completed expenses plus completed refunds. The formula adds refunds to net savings; it does not subtract them.

## `Savings Rate`

```DAX
DIVIDE([Net Savings], [Total Income], 0)
```

Divides net savings by total income. `DIVIDE` returns zero when the denominator is zero.

## `Total Transactions`

```DAX
CALCULATE(
    COUNTROWS(Transactions),
    Transactions[TransactionStatus] = "Completed"
)
```

Counts rows whose status is completed. The formula does not restrict transaction type, so completed income, expense, refund, and transfer rows are included.

## `Total Budget`

```DAX
SUM(Monthly_Budgets[BudgetAmountInr])
```

Sums the `BudgetAmountInr` model column in the current filter context.

## `Actual Expense`

```DAX
[Total Expenses]
```

Aliases the completed-expense measure. Its result depends on the active filter context and model relationships.

## `Goal Progress %`

```DAX
DIVIDE(
    SUM(Financial_Goals[CurrentSavedINR]),
    SUM(Financial_Goals[TargetAmountINR]),
    0
)
```

Divides summed saved amounts by summed target amounts in the current goal context; it is a ratio of totals, not an average of individual goal percentages. Returns zero when summed target amount is zero.

## `Remaining Goal Amount`

```DAX
SUM(Financial_Goals[TargetAmountINR])
-
SUM(Financial_Goals[CurrentSavedINR])
```

Calculates summed goal targets minus summed current savings in the current filter context.

## Calculation Notes

- Income, expense, and refund measures explicitly include only `Completed` transactions.
- Transfers are not included in those three measures because each filters to a different `TransactionType`.
- `Net Savings` adds refunds, as shown in the formula.
- `Total Transactions` counts every completed transaction row, regardless of type.
- The budget and actual-expense measures do not themselves define a matching month or year comparison. The model's separate date tables and the month-name visual are described in [Data Model](Data-Model.md) and [Dashboard Insights](Dashboard-Insights.md).
