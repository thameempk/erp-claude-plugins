# Business rules (edit this file for your ERP)

These rules turn everyday words into the right query. Keep them short and exact.

## Terms

| When the user says | Means |
| --- | --- |
| sales, revenue, turnover | `SUM(NetAmount)` from `reporting.SalesInvoiceLines` (excluding tax) |
| gross sales, sales with tax | `SUM(GrossAmount)` |
| outstanding, receivables, dues | `SUM(BalanceAmount)` from `reporting.CustomerOutstanding` |
| overdue | `DaysOverdue > 0` |
| customer | `CustomerName` (group by `CustomerCode, CustomerName` to keep namesakes apart) |

## Periods

- The fiscal year runs **1 April to 31 March**. "This year" = the current fiscal year;
  "FY 2026-27" = 2026-04-01 to 2027-03-31.
- Quarters: Q1 = Apr–Jun, Q2 = Jul–Sep, Q3 = Oct–Dec, Q4 = Jan–Mar.
- "This month" = from the 1st of the current month to today.

## Presentation

- Currency: INR, shown as ₹ with thousands separators; for large totals also give lakh/crore
  (1 lakh = 1,00,000; 1 crore = 1,00,00,000).
- Dates: DD-MMM-YYYY (e.g. 05-Nov-2026).
- Percentages to one decimal place.
