# Architecture

## Source data

`AdventureWorks Sales.xlsx` (Microsoft's official sample workbook) contains seven related sheets: **Sales**, **Sales Order**, **Sales Territory**, **Reseller**, **Date**, **Product** and **Customer**. Power Query loads each sheet, sets column data types, and stores the result in an import-mode model.

## Data model — star schema

```
                  ┌────────────┐
                  │    Date    │  (marked as date table)
                  └─────┬──────┘
      ┌────────────────┼────────────────┐
      │                │                │
┌─────▼─────┐    ┌──────▼──────┐   ┌─────▼──────┐
│  Product  │    │             │   │  Customer  │
└─────┬─────┘    │   Sales     │   └─────┬──────┘
      │          │  (fact: 15  │         │
┌─────▼─────┐    │  columns)   │   ┌─────▼──────┐
│ Reseller  │    │  qty, price │   │ SalesOrder │
└─────┬─────┘    │  cost, sales│   └─────┬──────┘
                │  amount     │
           ┌────▼─────┐       │
           │ Territory│       │
           └──────────┘       │
```

**Fact table:** `Sales` — one row per sales order line, with the numeric measures (Order Quantity, Unit Price, Extended Amount, discounts, Product Standard Cost, Total Product Cost, Sales Amount) and foreign keys.

**Dimensions:** `Date`, `Product`, `Customer`, `Reseller`, `SalesOrder`, `SalesTerritory`.

### Relationships

| From (fact) | To (dimension) | State |
|---|---|---|
| Sales[OrderDateKey] | Date[DateKey] | Active |
| Sales[DueDateKey] | Date[DateKey] | Inactive (role-playing) |
| Sales[ShipDateKey] | Date[DateKey] | Inactive (role-playing) |
| Sales[ProductKey] | Product[ProductKey] | Active |
| Sales[CustomerKey] | Customer[CustomerKey] | Active |
| Sales[ResellerKey] | Reseller[ResellerKey] | Active |
| Sales[SalesTerritoryKey] | SalesTerritory[SalesTerritoryKey] | Active |
| Sales[SalesOrderLineKey] | SalesOrder[SalesOrderLineKey] | Active |

The two inactive date relationships let the same Date table be used for order, due and ship dates via `USERELATIONSHIP` in future measures.

## DAX measures

All measures live on the `Customer` table in the field list but apply across the whole model.

| Measure | Expression |
|---|---|
| Total Sales | `SUM(Sales[Sales Amount])` |
| Total Cost | `SUM(Sales[Total Product Cost])` |
| Total Quantity | `SUM(Sales[Order Quantity])` |
| Gross Margin | `[Total Sales] - [Total Cost]` |
| Margin % | `DIVIDE([Gross Margin], [Total Sales])` |
| Sales PY | `CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Date'[Date]))` |
| YoY Growth % | `DIVIDE([Total Sales] - [Sales PY], [Sales PY])` |
| YTD Sales | `TOTALYTD([Total Sales], 'Date'[Date])` |
| YTD Sales PY | `CALCULATE([YTD Sales], SAMEPERIODLASTYEAR('Date'[Date]))` |
| YTD Growth % | `DIVIDE([YTD Sales] - [YTD Sales PY], [YTD Sales PY])` |
| Rolling 3M Avg | `AVERAGEX(DATESINPERIOD('Date'[Date], MAX('Date'[Date]), -3, MONTH), [Total Sales])` |

**Note on syntax:** the table is named `Date`, which is also a DAX function name. Always quote it as `'Date'[Date]` in time-intelligence expressions.

## Report layer

- **Page 1 — Executive summary:** four KPI visuals, a Category → Total Sales table, and a Date → Total Sales line chart.
- **Product Details — Drill-through page:** Category, Product, Sales Amount and Total Sales.

## Design decisions and next steps

- **No Azure Data Factory:** Azure is a paid service and unavailable here. The assignment permits scheduled SQL jobs instead; this project currently refreshes an imported model directly from the local workbook. Next step: move the source into SQL Server Express and add a scheduled refresh job.
- **Duplicate `*_data` tables:** the source workbook was initially imported twice, leaving unused copies in the model. The active model uses the renamed tables; removing the duplicates is a cosmetic next step.
- **Row-level security:** planned — a regional-manager role filtered to `Sales Territory[Region]`.
