# Customer-Sales-Dashboard-Excel-
An interactive Excel dashboard that compares sales executives across 8 regions. Choose a region in the slicer to update the tables and charts.

Dashboard preview

What it shows:
1.Top 5 and bottom 5 sales executives by total sales (bar chart for the top 5)
2.Away From Target % for the same two groups: the share of the target still left to achieve, so lower is better (pie chart for the bottom 5, line chart for the top 5)
3.Region slicer for Chennai, Delhi, Mumbai, Nagpur, Patna, Pune, Ranchi and Surat
Data

//The RAW DATA sheet has 141 sales executives with employee code, region, sales for Day 1 to Day 5, total sales, target, target hit % and away from target %.

Tools used:

Microsoft Excel: PivotTables, PivotCharts, slicers, value filters (Top/Bottom 5) and cell formatting.

Approach:
Understand the data
Build the logic based on the end result
Apply formulas
Create reports

How I built it:
1. Create the first PivotTable
Select all the data (Ctrl + A).
Go to Insert → PivotTable → From Table/Range → New Worksheet → OK.
Rename the sheets.


2.Add Sales Executive to Rows and Total Sales to Values.
Open the Row Labels filter, choose Value Filters → Top 10, set it to 5, and rename the headings.
To keep the column width fixed: right-click → PivotTable Options → Layout & Format → uncheck Autofit column widths on update.

3. Create the bottom 5 table
Select the PivotTable, hold Ctrl and drag it to another cell to copy it.
In the copy, open Value Filters and change Top to Bottom.
Format both tables using table colours, cell styles and conditional formatting.

4. Create the Away From Target % tables
Go to the raw data, then Insert → PivotTable → From Table/Range → Existing Worksheet, and pick a cell on the DASHBOARD sheet.
Add Sales Executive to Rows and Away From Target % to Values.
In Field Settings → Number Format, choose Percentage.
Apply a Top 5 filter (the largest gaps, matching the bottom sellers).
Copy the table with Ctrl + drag and change Top to Bottom (the smallest gaps, matching the top sellers).
Turn off autofit and rename the headings.
To hide totals: PivotTable Options → Totals & Filters → uncheck the grand totals.


5. Add the charts
Select a table, then go to Analyze → PivotChart.
Add a bar chart for the top sellers, a pie chart and a line chart for the Away From Target % tables.
Right-click a field button on each chart → Hide All Field Buttons on Chart.
Format the charts and add a background colour to the dashboard.


6. Add the region slicer
Select the first table → Analyze → Insert Slicer → Region → OK.
Set Columns to 8 to make it horizontal.
In Slicer Settings, uncheck Display header.
Create a New Slicer Style and colour the whole slicer and its selected, unselected and hovered items.


7. Connect the slicer to every table

By default the slicer may update only one table and chart. Right-click it → Report Connections → tick all the PivotTables → OK.

8. Clean up the view
In the View tab, uncheck Headings, Gridlines and Formula Bar.
For full screen, press Alt, V, U.
How to use

Download Customer_Sales_Dashboard.xlsm, open it in desktop Excel, and click a region. The file contains a VBA macro for slicer connections; the slicer filtering itself is a built-in Excel feature.

Author

Sahil Patil
