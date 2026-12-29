# Personal Finance & Expense Analysis | Financial Analytics Dashboard

A Power BI portfolio project for exploring synthetic household transactions, income, expenses, budgets, accounts, and financial goals. The repository includes the source Excel workbook, the implemented PBIX report, and screenshots of its three report pages.

> **Data notice:** The workbook's `Read_Me` sheet identifies all records as synthetic and fictional, created for educational and portfolio use. The project is not based on real personal or banking data.

## Project Overview

The workbook contains transaction records and related category, account, budget, and goal data for the period **1 January 2023 to 31 December 2025**, denominated in Indian Rupees (INR). The Power BI report presents an overview of income and expenses, budget and goal tracking, and transaction analysis.

The project is intended to make household cash-flow and spending patterns easier to explore, compare planned budgets with recorded expenses, and review progress toward savings goals. See [Project Overview](Documentation/Project-Overview.md) for the analytical scope and [Dataset Documentation](Documentation/Dataset-Documentation.md) for workbook details and known limitations.

## Objectives

- Analyse income, expenses, refunds, and transaction activity.
- Review net savings and savings rate.
- Explore spending by category, merchant, payment method, account, and time.
- Compare budget totals with actual expenses.
- Review financial-goal progress and status.
- Present these measures through an interactive Power BI report.

## Tools and Technologies

- Microsoft Power BI
- Microsoft Excel
- Power Query
- DAX
- Git and GitHub

The PBIX stores its report definitions, measures, and model. Its package did not expose Power Query (M) query definitions during inspection, so the exact transformation steps cannot be documented as verified. See [Data Cleaning](Documentation/Data-Cleaning.md).

## Dataset Overview

Dataset source: [`Personal_Finance_Expense_Analysis_Dataset.xlsx`](Dataset/Personal_Finance_Expense_Analysis_Dataset.xlsx). The workbook's `Read_Me` worksheet describes the data as synthetic, covering 36 months from 2023 through 2025. Counts below are data rows, excluding headers; the `Transactions` count is the defined Excel table range.

| Worksheet | Data rows | Columns | Contents |
|---|---:|---:|---|
| `tblTransactions` | 60 | 2 | Category and record-count summary |
| `Transactions` | 22,129 | 20 | Transaction facts, classifications, dates, amounts, and status |
| `Categories` | 29 | 6 | Category definitions and parent groupings |
| `Accounts` | 9 | 6 | Account attributes and opening balances |
| `Monthly_Budgets` | 720 | 9 | Monthly planned amounts by category |
| `Financial_Goals` | 12 | 8 | Goal targets, current savings, dates, and status |
| `Data_Dictionary` | 49 | 5 | Field descriptions and suggested types |
| `Read_Me` | 22 | 2 | Dataset notes, validation summary, and accounting guidance |

The PBIX model contains **22,133 `Transactions` rows**, four more than the workbook's defined transaction table. This difference is unresolved and should be investigated before treating workbook and report totals as identical. The workbook also documents repeated transaction IDs, blank optional fields, mixed date/amount storage, and inconsistent text formatting. See [Dataset Documentation](Documentation/Dataset-Documentation.md) and [Data Cleaning](Documentation/Data-Cleaning.md).

## Dashboard Pages

The PBIX contains the following three pages. The supplied screenshots are static captures; open the PBIX in Power BI Desktop to interact with the report.

### 1. Financial Overview

KPI cards show **Total Income**, **Total Expenses**, **Net Savings**, **Savings Rate**, and **Total Transactions**. Charts show income versus expenses by year, expenses by category, the top 10 spending merchants, and expenses by payment method. Slicers are provided for transaction date, category, payment method, and account.

![Financial Overview](<Dashboard-Screenshots/Financial_Overview.png>)

### 2. Budget & Financial Goals

KPI cards show **Total Budget**, **Actual Expense**, **Goal Progress %**, and **Remaining Goal Amount**. A month-name chart compares budget and actual expense; goal visuals show progress by goal and goal-status distribution. The PBIX uses separate auto date tables for budget and transaction dates rather than a shared date dimension, so monthly budget-to-actual comparisons require care; see [Dashboard Insights](Documentation/Dashboard-Insights.md).

![Budget & Financial Goals](<Dashboard-Screenshots/Budget and Financial Goals .png>)

### 3. Transaction Analysis

Donut charts show transaction type and payment status by transaction count. Bar charts show expenses by account and the top 10 spending categories; a line chart shows spending trend over time.

![Transaction Analysis](<Dashboard-Screenshots/Transaction_Analysis.png>)

## Repository Structure

```text
Personal-Finance-Expense-Analysis/
├── Dataset/
│   ├── Personal_Finance_Expense_Analysis_Dataset.xlsx
│   └── .gitkeep
├── PowerBI/
│   ├── Personal_Finance_Expense_Analysis_Premium_Light.pbix
│   └── .gitkeep
├── Dashboard-Screenshots/
│   ├── Financial_Overview.png
│   ├── Budget and Financial Goals .png
│   ├── Transaction_Analysis.png
│   └── .gitkeep
├── Documentation/
│   ├── Project-Overview.md
│   ├── Dataset-Documentation.md
│   ├── Data-Cleaning.md
│   ├── DAX-Measures.md
│   ├── Dashboard-Insights.md
│   └── Data-Model.md
├── README.md
└── .gitignore
```

The report's custom theme, **Personal Finance Premium Light**, is embedded in the PBIX as `Personal_Finance_Premium_Light_Theme.json`; there is no separate theme JSON file in `PowerBI/`.

## Open and Explore

1. Open [`Dataset/Personal_Finance_Expense_Analysis_Dataset.xlsx`](Dataset/Personal_Finance_Expense_Analysis_Dataset.xlsx) in Excel to inspect the worksheets, `Read_Me`, and `Data_Dictionary`.
2. Open [`PowerBI/Personal_Finance_Expense_Analysis_Premium_Light.pbix`](PowerBI/Personal_Finance_Expense_Analysis_Premium_Light.pbix) in Power BI Desktop.
3. Use the report page tabs to navigate. On **Financial Overview**, use the transaction-date, category, payment-method, and account slicers. The other pages have no slicer visuals in the extracted report definition.
4. Review the [DAX measures](Documentation/DAX-Measures.md), [data model](Documentation/Data-Model.md), and [dashboard visual guide](Documentation/Dashboard-Insights.md) alongside the report.

The Excel file is **2,230,941 bytes** and the PBIX is **765,935 bytes**, both below GitHub's 100 MB regular Git file limit at the time of this documentation review.

## Analytical Capabilities

The project demonstrates dataset profiling, financial KPI design, DAX measure development, model inspection, Power BI visual analysis, and documentation of data-quality limitations. Measure formulas and relationships are documented from the PBIX in [DAX Measures](Documentation/DAX-Measures.md) and [Data Model](Documentation/Data-Model.md).

## Conclusion

The repository provides an inspectable portfolio example of a synthetic personal-finance report spanning cash flow, spending patterns, budgets, and goals. Its documentation distinguishes verified report behavior from source-data caveats, including the unresolved difference between the workbook and PBIX transaction row counts. No real-world financial conclusions are claimed.
