# 10-Minute Final Presentation — Outline

Total time: 10 minutes. Talk track below; keep the demo live rather than reading slides.

## 0:00–1:00 — The problem

- Businesses need fast answers about sales performance: how much we sold, how profitable it was, and how it compares with last year.
- Raw tables cannot answer that. The project builds a report that turns source data into decisions.

## 1:00–2:30 — Data and tools

- Source: Microsoft's AdventureWorks sample workbook — seven related tables (Sales, Product, Customer, Reseller, Date, Territory, Sales Order).
- Tools: Power BI Desktop, Power Query for shaping, DAX for calculations — all free.
- Mention the constraint: no paid Azure licence, so no Data Factory pipeline.

## 2:30–4:30 — Design (star schema)

- Show the architecture diagram from `ARCHITECTURE.md`.
- One fact table (Sales) in the centre, six dimensions around it.
- Explain why keys, not text, connect the tables — one-to-many relationships.
- Mention the role-playing Date table: order date active, due and ship dates inactive for later use.

## 4:30–6:00 — DAX measures

- Walk through the progression: `Total Sales` → `Total Cost` → `Gross Margin` → `Margin %`.
- Then time intelligence: YTD, same period last year, YoY growth, rolling 3-month average.
- Call out the gotcha: the table is named `Date`, which collides with the DAX `DATE` function, so it must be written `'Date'[Date]`.

## 6:00–8:00 — Live demo

1. Open Page 1: show the four KPI visuals and read approximate values.
2. Click a category in the Category table — show the KPIs cross-filter.
3. Show the monthly trend line.
4. Right-click a category → Drill through → Product Details.
5. Refresh the data to show the model is live.

## 8:00–9:00 — Challenges

- Date-function name collision and the quoting fix.
- Duplicate tables from an initial double import; the active model uses the renamed tables.
- External-tool write limitations with the newest Power BI Desktop version, worked around by entering measures directly in the UI.

## 9:00–10:00 — Results and next steps

- Result: a working model with 11 DAX measures and two report pages.
- Next: row-level security for regional managers, SQL Server source with scheduled refresh, publish to the Power BI Service, and remove the duplicate tables.

## Presentation checklist

- [ ] Architecture diagram exported as an image for a slide
- [ ] Screenshot of Page 1 for a slide
- [ ] Demo rehearsed with the workbook in Downloads
- [ ] Reflection written in your own words (what you learned, what you owned)
