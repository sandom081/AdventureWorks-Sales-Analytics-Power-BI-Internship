# Individual reflection — starting draft

> The final submission must be in your own words. Use this as a structure and replace anything that does not sound like you. Keep it to roughly 250–350 words.

---

## What I built

I built an end-to-end Power BI project using Microsoft's AdventureWorks sample workbook. The source has seven related tables. I loaded them into Power BI Desktop, shaped them with Power Query, and designed a star schema with one fact table (Sales) and six dimensions. On top of that model I wrote eleven DAX measures, including year-to-date, year-over-year growth, margin percentage and a rolling three-month average. Finally I built an executive summary page with KPI visuals and a product detail page.

## What I owned

I owned the whole build: choosing the dataset, importing and typing the data, designing the relationships, writing the measures, building the report pages, and documenting the project in the repository. I also had to debug problems as they came up rather than following a recipe.

## What I learned

The biggest technical lesson was about the **Date** table. I named it `Date`, which is also a DAX function, so time-intelligence formulas failed until I learned to write `'Date'[Date]` with quotes. Marking the table as an official date table was also essential. I learned that model design comes before measures: getting the relationships right made every later calculation simpler.

A second lesson was about tooling. Some tools that can read a Power BI model cannot write to the newest Power BI Desktop version. I worked around that by entering measures directly in the Power BI interface and verifying them afterwards, rather than assuming a script had worked.

## Challenges

- An initial double import left duplicate tables in the model, so some relationships were ambiguous. The active model uses the renamed tables.
- Drill-through configuration and row-level security needed careful UI steps; I documented both so they can be reproduced.
- Time intelligence needed both correct syntax and a marked date table.

## What I would do next

With more time I would move the source into SQL Server with a scheduled refresh, finish row-level security for regional managers, publish the report to the Power BI Service, and record a short demo. I would also remove the duplicate tables to leave a perfectly clean model.

## How this helps me

This project taught me to think in terms of models, measures and users rather than just charts. I am more confident reading a DAX error and more careful about verifying that a change actually saved.
