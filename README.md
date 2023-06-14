# Coffee Sales Dashboard — Excel project

A compact, end-to-end Excel workbook that demonstrates how to gather and transform data, then build an interactive coffee sales dashboard using built-in Excel features.

This repo contains an exercise workbook that walks through: getting customer and product details into an orders table (using XLOOKUP and INDEX/MATCH), calculating sales, converting the range to a table, and building PivotTables/PivotCharts with slicers and a timeline to create a dynamic dashboard.

What you'll find

- The Excel workbook with the data and finished dashboard.
- Example data sheets: Orders, Customers, Products, plus sheets for the Pivot tables and the Dashboard.

Key steps (high level)

1. Gather and enrich data: use XLOOKUP and INDEX+MATCH to bring customer and product info into the orders table.
2. Calculate derived columns: unit price × quantity to get sales, plus small helper columns (full coffee type name, roast name, etc.).
3. Convert the range to an Excel Table so the PivotTables update automatically when the source changes.
4. Build PivotTables and PivotCharts for: total sales over time, sales by country, and top 5 customers.
5. Add interactive controls: Timeline (order date) and Slicers (roast type, size, loyalty card) and connect them to all charts.
6. Layout and polish: format charts, create a dashboard sheet, place visuals and controls, then hide UI elements for a cleaner view.

Techniques and Excel features used

- XLOOKUP, INDEX + MATCH, IF
- Excel Tables (Ctrl+T)
- PivotTables & PivotCharts
- Timeline and Slicers
- Custom formatting and chart styling

