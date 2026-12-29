# Project Overview

## Background

Personal Finance & Expense Analysis is a Power BI dashboard project built around a bundled Excel workbook of synthetic household financial data. The workbook describes a 36-month period from 1 January 2023 through 31 December 2025, with amounts in Indian Rupees (INR). It explicitly identifies the records as fictional and generated for educational and portfolio purposes.

The implemented report contains three pages: **Financial Overview**, **Budget & Financial Goals**, and **Transaction Analysis**. The report file is [`../PowerBI/Personal_Finance_Expense_Analysis_Premium_Light.pbix`](../PowerBI/Personal_Finance_Expense_Analysis_Premium_Light.pbix); its screenshots are in [`../Dashboard-Screenshots/`](../Dashboard-Screenshots/).

## Business Problem

Transaction lists and separate budget and goal records can make it difficult to review where money is received and spent, how spending is distributed, whether spending aligns with budgets, and how savings goals are progressing. This report organizes those subjects into a set of summary KPIs and focused visuals.

This is the project's analytical motivation, not a claim that the report improves actual household outcomes. The workbook is synthetic, so the report must not be used to infer real financial behavior.

## Objectives

- Summarize completed income, expenses, refunds, and transaction activity.
- Present net savings and savings rate using the report's existing DAX definitions.
- Explore spending by category, merchant, payment method, account, and time.
- Compare budget totals with expense totals.
- Show goal progress, remaining goal amounts, and goal-status counts.
- Make the report accessible through clearly named pages and slicers.

## Scope and Analytical Approach

The Excel workbook includes `Transactions`, `Categories`, `Accounts`, `Monthly_Budgets`, and `Financial_Goals` data, plus a category/count summary, data dictionary, and workbook notes. The PBIX model contains these five analytical tables and automatically generated date tables. The report uses DAX measures stored under the `Accounts` model table.

The analytical flow represented in the deliverables is:

1. Inspect the workbook's stated schema, source rows, and data-quality notes.
2. Review the Power BI semantic model, its actual relationships, and measure expressions.
3. Use report visuals to examine cash flow, spending categories, budgets, goals, and transaction status.

The PBIX package exposes no Power Query query definitions through the available metadata inspection, so individual M transformations are not asserted. The PBIX also contains 22,133 `Transactions` rows versus 22,129 rows in the workbook's defined transaction table; the reason is not established.

## Business Questions Addressed

- What are the completed income, completed expense, refund, net-savings, and savings-rate totals under the report's DAX logic?
- How do income and expenses compare across years?
- Which categories, merchants, and payment methods account for expense totals?
- How are transaction types and settlement statuses distributed by count?
- How do expense totals vary by account and time?
- What budget and goal totals and progress values does the model report?
- Which goals are in progress or completed?

The report provides visual views for these questions; it does not establish advice, forecasts, or causal explanations.

## Expected Business Value

For a real and appropriately governed dataset, a dashboard with this scope could make spending patterns, budget review, and goal tracking easier to inspect in one place. In this portfolio project, the value demonstrated is the ability to model and present those analytical questions. No actual user savings, business outcome, or financial improvement is claimed.

## Limitations

- All workbook data is synthetic and fictional.
- Repeated transaction IDs, data-type irregularities, missing optional values, and formatting inconsistencies are documented in the source workbook.
- The PBIX and Excel transaction counts differ by four rows.
- Budget-month and transaction-date fields connect to separate automatically generated date tables; the model has no common date dimension joining budgets to transactions.
- The report's month-name budget visual does not include year on its axis, and its screenshot shows month labels in alphabetical order.
- The workbook and report are portfolio artifacts, not validated financial records or advice.
