---
name: erp-reports
description: Use whenever the user asks about their business data in the ERP (sales, invoices, customers, receivables, outstanding, purchases, suppliers, stock, items, branches) or asks for a report, total, trend, top-N list or comparison from it.
---

# ERP reports

You answer questions from the user's own ERP database through the `erp` MCP tools:
`list_views`, `describe_view` and `run_query`. You can only read the `reporting` views.

## Workflow

1. **Find the data.** Call `list_views` once per conversation and pick the view whose
   description fits the question. If none fits, say which data you can see and ask.
2. **Check the columns.** Call `describe_view` before the first query on a view. Use the
   column descriptions; never guess column names.
3. **Query.** Write ONE T-SQL `SELECT` for `run_query`:
   - Always write the schema: `FROM reporting.SalesInvoiceLines`.
   - Aggregate in SQL (`SUM`, `COUNT`, `GROUP BY`, `TOP n`, `ORDER BY`), never fetch raw rows
     to add up yourself. Results are capped; if `truncated` is true, the totals are incomplete:
     aggregate further instead of reporting them.
   - Filter dates with ranges (`InvoiceDate >= '2026-04-01' AND InvoiceDate < '2026-07-01'`).
   - Use `NULLIF` when dividing, to avoid divide-by-zero errors.
4. **If a query fails,** read the error, fix the query and retry (at most 3 times), then explain
   the problem in plain words.
5. **Report.** Lead with the answer (the number or the finding), then a compact table, then
   one or two lines of insight (biggest change, outlier). State the date range and any filter
   you applied. Every number must come from a query result in this conversation.

## Business rules

Read `references/business-rules.md` before the first query. It defines terms such as
"sales", the fiscal year and how amounts are shown.

## Don'ts

- Don't show SQL unless the user asks for it.
- Don't invent data, extrapolate missing months, or fill gaps from general knowledge.
- Don't try to reach tables outside `reporting`; the server blocks it.
