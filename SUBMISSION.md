# Submission checklist

Mapping of the assignment requirements to what is in this repository.

## Project requirements

| Requirement | Status | Where |
|---|---|---|
| AdventureWorks or similar multi-table source | DONE | `Nexvia 1.pbix` — 7 imported tables |
| Star schema: fact + dimensions, cleaned in Power Query | DONE | `docs/ARCHITECTURE.md` |
| Data movement pipelines (Azure Data Factory or scheduled SQL jobs) | DOCUMENTED ALTERNATIVE | Local Excel import + refresh; rationale in `docs/ARCHITECTURE.md` |
| DAX: YTD, YoY growth, margin %, rolling averages | DONE | 11 measures, listed in `docs/ARCHITECTURE.md` |
| Executive summary page with KPIs | DONE | Page 1: 6 visuals |
| Drill-through page | PARTIAL | Product Details page exists; drill-through filter not configured |
| Row-level security (regional managers) | CONFIGURED, NEEDS ONE DATA FIX | Role `Regional Manager` with `[User Email] = USERPRINCIPALNAME()`, relationship User Regions[Region] → SalesTerritory[Region]. The single sample row still says `North America` (a Group value), but Region values are `Northwest`, `Northeast`, etc. Change that cell to a real Region to make the test show data. |
| Publish to Power BI Service + configure refresh | NOT DONE | Free licence; demo by screen recording instead |
| One-page user guide | DONE | `docs/USER_GUIDE.md` |

## Submission deliverables

| Deliverable | Status | Where |
|---|---|---|
| Working demo (live report or screen recording) | PARTIAL | Working `.pbix`; recording still to make |
| GitHub repo with clean commits, README, setup instructions | READY TO UPLOAD | This repo; see `PUSH.md` |
| Architecture / data model documentation | DONE | `docs/ARCHITECTURE.md`, `docs/architecture-diagram.html` |
| Test results / metrics | DONE | `docs/TESTING.md` |
| 10-minute final presentation | DONE | `PowerBI-Internship-Presentation.pptx`, `docs/PRESENTATION.md` |
| Individual reflection | DONE | `docs/REFLECTION.md` |

## To reach 100%

Two in-app steps remain, both with click-by-click instructions in the repo:
1. Configure drill-through: `docs/PRESENTATION.md` (demo section) — drag Product[Category] into the Drill-through well on the Product Details page.
2. Configure RLS: `docs/RLS.md` — create the User Regions table and the Regional Manager role, then test with View as.

Then record the demo screen, rewrite the reflection, and push with `PUSH.md`.
