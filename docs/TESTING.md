# Verification / Test results

Checks performed against the saved report (`Nexvia 1.pbix`) using Tabular Editor 2 and direct inspection of the report definition inside the `.pbix` package.

| Check | Result | Evidence |
|---|---|---|
| Report opens in Power BI Desktop 2.160 | PASS | Opened successfully; last save 27 Nov 2026, 19:10 |
| Source tables imported | PASS | 7 sheets from AdventureWorks Sales.xlsx loaded |
| Measures present | PASS | 11 measures found in the model |
| Total Sales = `SUM(Sales[Sales Amount])` | PASS | Expression read back from model |
| Total Cost, Total Quantity, Gross Margin, Margin % | PASS | Expressions read back from model |
| YTD Sales uses quoted `'Date'[Date]` | PASS | `TOTALYTD([Total Sales], 'Date'[Date])` |
| Sales PY / YoY Growth % | PASS | `SAMEPERIODLASTYEAR('Date'[Date])` used correctly |
| YTD Sales PY / YTD Growth % | PASS | Expressions read back from model |
| Rolling 3M Avg | PASS | `AVERAGEX(DATESINPERIOD(...))` |
| Date table marked as date table | PASS | `DataCategory = Time` |
| Report pages | PASS | 2 pages: Page 1, Product Details |
| Executive summary visuals | PASS | 6 visuals: 4 KPI charts, 1 line chart, 1 category table |
| Trend line has measure | PASS | lineChart fields: Date + Total Sales |
| Category detail has values | PASS | tableEx fields: Category + Total Sales |
| Product Details table fields | PASS | Category, Product, Sales Amount, Total Sales |
| Drill-through filter configured | DONE | `pageBinding` of type Drillthrough on Product Details with `Product[Category]` |
| Row-level security role configured | DONE | Role `Regional Manager`, filter `[User Email] = USERPRINCIPALNAME()` |
| RLS relationship | DONE | `User Regions[Region] → SalesTerritory[Region]`, active |
| RLS sample data matches a real Region | NOT DONE | Sample row says `North America` (a Group value); real Region values are `Northwest`, `Northeast`, `Central`, `Southwest`, `Southeast`, `Canada`, `France`, `Germany`, `Australia`, `United Kingdom`, `Corporate HQ`. |
| Published to Power BI Service | NOT DONE | Free licence; screen recording used instead |

## Notes

- The 11 measures are stored under the **Customer** table in the field list; this is cosmetic and does not affect calculations.
- Duplicate `*_data` tables from an initial double import remain in the model. The active model uses the renamed tables.
- Programmatic attempts to inject drill-through metadata into the `.pbix` were rejected by Power BI Desktop, so the file was left in its last known-good state. The manual steps are in `docs/PRESENTATION.md` and `docs/RLS.md`.
