# Individual reflection

This project took me from a blank Power BI file to a working, documented analytics report. I used Microsoft's AdventureWorks sales workbook as the source because it has seven related tables and is close enough to a real business dataset to make the modelling decisions meaningful.

## What I did

I imported the workbook into Power BI Desktop, shaped the tables in Power Query, and organised them into a star schema with Sales as the fact table and Date, Product, Customer, Reseller, Sales Territory and Sales Order as dimensions. I then wrote eleven DAX measures covering totals, margin, year-to-date sales, prior-year comparison, YoY and YTD growth, and a rolling three-month average. On top of the model I built an executive summary page with KPI cards, a category breakdown and a sales trend, plus a product detail page with drill-through and a row-level security role. The whole project is in a GitHub repository with setup instructions, an architecture diagram, a user guide, test results and a presentation deck.

## What I learned

The hardest lesson was that the model has to be right before the measures. Early on I had a duplicate import, which left overlapping tables and ambiguous relationships. Once I cleaned that up, the DAX became much simpler to write and reason about.

I also learned to read DAX errors rather than guess. Naming my date table `Date` collided with the DAX function of the same name, so time-intelligence calculations failed until I wrote `'Date'[Date]` and marked the table as an official date table. That one fix unlocked YTD, PY and rolling-average measures.

A third lesson was about verification. Some tools could read my model but could not write to the current Power BI Desktop version. Instead of trusting a script that reported success, I went back into the interface, entered the measures directly, and then checked the saved file. I now treat "saved" and "verified" as two different things.

## What I would improve

With more time I would clean out the leftover duplicate tables, move the source into SQL Server with a scheduled refresh, publish to the Power BI Service, and replace the static sample user mapping in the RLS table with a real list of regional managers. I would also record a short demo so someone who opens the repository can see the report in action without running it themselves.

Overall, the project made me much more comfortable with the full chain — from raw tables to a model, from measures to a report, and from a local file to a documented submission.
