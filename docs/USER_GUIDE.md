# User Guide — AdventureWorks Sales Report

## Opening the report

Open `Nexvia 1.pbix` in Power BI Desktop. Click **Refresh** on the Home ribbon to load the latest data from the AdventureWorks workbook.

## Page 1 — Executive summary

This page answers "how are we doing?" at a glance.

- **YTD Sales** — sales accumulated from the start of the fiscal year to the selected date.
- **Total Sales** — all sales in the current filter context.
- **Margin %** — gross margin as a share of sales.
- **YoY Growth %** — growth versus the same period last year.

The **Category** table shows sales by product category. The **line chart** shows the sales trend over time; expand it by year, quarter or month using the drill controls on the chart.

## Product Details page

Right-click a category in the Category table and choose **Drill through → Product Details** to see the individual products behind that category, with their sales amounts and total sales.

## Filtering

Use the **Filters** pane on the right, or click a bar/category in a visual to cross-filter the rest of the page. Click the same item again, or use **Reset to default** in the Filters pane, to clear a filter.

## Understanding the measures

Measures recalculate for whatever is selected. If you select one category, the KPI cards show that category's YTD sales, margin and growth. If nothing is selected, they show the whole business.

If a time-intelligence measure shows blank, check that the report has a date in context and that the **Date** table is marked as the date table.

## Need help?

See `SETUP.md` for data-source problems and `ARCHITECTURE.md` for how the model is built.
