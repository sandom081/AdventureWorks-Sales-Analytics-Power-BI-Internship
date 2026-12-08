# Setup Instructions

## 1. Install Power BI Desktop (free)

1. Open the Microsoft Store.
2. Search for **Power BI Desktop**.
3. Click **Install**, then **Open** once it finishes.

## 2. Get the source data

The report reads from this workbook:

`AdventureWorks Sales.xlsx` — the official Microsoft sample, available from:
`https://github.com/microsoft/powerbi-desktop-samples/raw/main/AdventureWorks%20Sales%20Sample/AdventureWorks%20Sales.xlsx`

1. Download it.
2. Put it in your **Downloads** folder: `C:\Users\<your name>\Downloads\AdventureWorks Sales.xlsx`

If you put it somewhere else, you can repoint it later: **Home → Transform data → Data source settings → Change source**.

## 3. Open the report

1. Double-click `Nexvia 1.pbix` in this repository.
2. If Power BI asks about the data source, select the Excel file from Downloads.
3. Click **Refresh** on the Home ribbon. The tables will reload from the workbook.

## 4. Check the model loaded

- In the Data pane on the right you should see tables: Customer, Date, Product, Reseller, Sales, SalesOrder and SalesTerritory.
- Expand **Customer** to find the 11 measures (they are stored there; they still calculate over all data).
- The **Date** table is marked as the official date table — time intelligence needs this.

## 5. Common issues

| Symptom | Fix |
|---|---|
| "Data source not found" | Repoint Data source settings to the downloaded Excel file |
| Measures show blank | Click Refresh; the source workbook must be present |
| DAX error mentioning `DATE` | Always write `'Date'[Date]` with quotes — `Date` is also a DAX function name |

## No paid account needed

Everything above works in Power BI Desktop for free. A Power BI Pro licence is only required to publish to the Power BI Service and share with others. This submission uses a screen recording as the demo, so no Pro licence is needed.
