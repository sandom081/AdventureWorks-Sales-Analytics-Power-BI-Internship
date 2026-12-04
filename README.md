# AdventureWorks Sales Analytics — Power BI Internship Project

An end-to-end Business Intelligence project built with **free tools**: Power BI Desktop, Power Query, and DAX. It turns the AdventureWorks sample workbook into a star-schema semantic model with time-intelligence measures and an executive report.

## What's in this repository

| File | Purpose |
|---|---|
| `Nexvia 1.pbix` | Working Power BI report (data model + report pages) |
| `docs/SETUP.md` | How to open the report and reconnect the source data |
| `docs/ARCHITECTURE.md` | Data model, star schema, relationships and DAX measures |
| `docs/USER_GUIDE.md` | One-page guide for report users |
| `docs/PRESENTATION.md` | Outline and timing for the 10-minute final presentation |
| `docs/RLS.md` | Click-by-click row-level security setup |
| `docs/REFLECTION-draft.md` | Starting draft for the individual reflection (rewrite in your own words) |
| `docs/architecture-diagram.html` | Diagram for presentation slides (open in a browser) |
| `docs/deck-spec.json` | Source spec for the slide deck |
| `PowerBI-Internship-Presentation.pptx` | 10-slide deck with speaker notes |

## Tools used (all free)

- **Power BI Desktop** — data import, Power Query transformations, DAX, report authoring
- **Power Query** — shaping and typing the source tables
- **DAX** — 11 measures including YTD, year-over-year, margin % and rolling average
- **Tabular Editor 2** (free, open source) — model inspection during development

No paid licence is required to build or view the report on the desktop. Power BI Pro would only be needed to publish and share through the Power BI Service; this submission uses a screen recording as the working demo instead.

## Report pages

1. **Page 1 — Executive summary:** four KPI visuals (YTD Sales, Margin %, Total Sales, YoY Growth %), a category detail table and a monthly trend line.
2. **Product Details — Drill-through page:** product-level detail (Category, Product, Sales Amount, Total Sales).

## Quick start

See [`docs/SETUP.md`](docs/SETUP.md). In short: install Power BI Desktop, place the AdventureWorks workbook in your Downloads folder, open `Nexvia 1.pbix`, and refresh.

## Deliverables status

- [x] Working demo (.pbix with data and report pages)
- [x] Clean model with star schema and DAX measures
- [x] Architecture and setup documentation
- [x] One-page user guide
- [ ] Screen recording of the report (required instead of live publish)
- [ ] Row-level security role
- [x] 10-minute presentation deck with notes
- [x] Reflection draft (rewrite in your own words before submitting)
- [x] Row-level security instructions (setup itself still to do in the report)

## Design note on data movement

The assignment allows scheduled SQL jobs when Azure Data Factory is unavailable. This project keeps the data in an imported model refreshed from the local Excel source, which is the equivalent free, offline approach. Moving the source into SQL Server with a scheduled job is listed as a next step in the architecture document.
