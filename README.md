🛒 Blinkit Grocery Sales Analysis (MySQL + Power BI)
📘 Overview

An analysis of Blinkit grocery sales data. MySQL is used for exploration, cleaning checks, business queries and validation. An interactive Power BI dashboard presents the results.

🎯 Business Problem

Which product and outlet groups drive sales, and how do they compare on average sales, record count and rating?

🛠️ Tools
MySQL: data cleaning, analysis queries (CTEs, window functions) and views
Power Query: loading and preparing the Excel data
Power BI and DAX: dashboard and KPIs
📂 Files
File	Description
BlinkIT_Grocery_Data.xlsx	Source data for Power BI
BlinkIT_Grocery_Data.csv	Same data, imported into MySQL
blinkit_analysis.sql	Cleaning, analysis queries and views
Blinkit_analysis.pbix	Power BI report
dashboard.png	Dashboard screenshot
📸 Dashboard

Blinkit dashboard

🧹 Data Preparation
8,523 records and 12 columns
Standardised LF, low fat and reg to Low Fat and Regular
Checked for duplicates, NULLs and invalid values
Kept 1,463 records with blank Item Weight as NULL
Cross-checked record count and total sales between MySQL and Power BI
📊 DAX Measures
DAX
Total Sales = SUM(Blinkit[Sales])
Avg Sales = AVERAGE(Blinkit[Sales])
Count of Items = COUNTROWS(Blinkit)
Avg Rating = AVERAGE(Blinkit[Rating])

Count of Items is the number of item-outlet records, not unique products.

⚙️ Dashboard Features
KPI cards, donut, bar, area and funnel charts, and an outlet type table
Slicers for outlet location, outlet size and item type
Metric selector for sales, average sales, item count and rating
💡 Key Insights
KPIs: $1.20M total sales, $141 average sales, 8,523 records
Low Fat products contribute about 65% of sales
Tier 3 locations lead with $472K
Medium outlets lead with $508K
Supermarket Type1 contributes about two thirds of sales
Fruits and Vegetables and Snack Foods are the top categories
🚀 How to Use
Clone or download this repository.
Open Blinkit_analysis.pbix in Power BI Desktop.
To refresh, update the Excel file path under Transform data → Data source settings.
For SQL, create the database, import the CSV as blinkit grocery data with Item Weight as Text, then run blinkit_analysis.sql.
🔍 Future Enhancements
Add order dates and profit data for trend and profitability analysis
Add outlet-level comparison and drill-through
Publish to Power BI Service
