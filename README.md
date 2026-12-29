# 📊 Sales Dashboard – Power BI

An interactive Power BI dashboard that analyses 2026 sales by month, country, sales channel and product category for an outdoor, travel and fitness products business in 17 European countries.

![Sales Dashboard](Sales_Dashboard.png)

## 🎯 Objective

To answer these business questions:

- How do revenue and gross profit change through the year?
- Which countries bring in the most revenue?
- Which sales channels sell the most, and which are the most profitable?
- Which product categories earn the most profit?

## 📁 Dataset

This project uses a sample sales dataset (`Sales_Data.xlsx`).

- **Rows:** 2,707 orders
- **Period:** 1 January to 30 December 2026
- **Coverage:** 17 countries, 4 regions, 4 sales channels, 5 product categories, 20 products
- **Main columns:** Order Date, Region, Country, Sales Channel, Customer Type, Product Category, Product, Units Sold, Unit Price, Discount %, Unit Cost, Revenue, COGS, Gross Profit

## 📌 Key Metrics

| Metric | Value |
|---|---|
| Total Revenue | 645.22K |
| Total Gross Profit | 296.38K |
| Gross Margin | 45.94% |
| Total Orders | 2,707 |
| Total Quantity | 6,698 |

## 📈 Dashboard Features

- KPI cards for revenue, gross margin, gross profit, orders and quantity
- Monthly revenue and gross profit trend
- Top 5 countries by revenue (bar chart and map)
- Revenue by sales channel
- Gross profit by product category
- Slicers for quarter, month, product category, country and region

## 💡 Key Insights

- **Monthly trend:** June has the highest revenue (69.50K) and February the lowest (35.65K). Revenue peaks again in November (65.52K).
- **Countries:** The United Kingdom (74.43K) and Germany (70.03K) lead. The top 5 countries bring in about 46% of total revenue.
- **Sales channels:** Online Store brings in 40.34% of revenue. Corporate is second with 27.84%, but has the lowest margin (42.09%, against about 47% for the other channels).
- **Product categories:** Camping earns the most gross profit (84.95K) but has the lowest margin (42.79%). Fitness earns the least (28.46K) but has the highest margin (51.23%).

## 🧮 DAX Measures

```dax
Total Revenue = SUM(SalesDataTable[Revenue])

Total Gross Profit = SUM(SalesDataTable[Gross Profit])

Gross Margin = DIVIDE([Total Gross Profit], [Total Revenue])

Total Orders = DISTINCTCOUNT(SalesDataTable[ID])

Total Quantity = SUM(SalesDataTable[Units Sold])
```

## 🛠️ Tools Used

- **Power BI Desktop:** dashboard and data model
- **Power Query:** loading the data and setting data types
- **DAX:** measures and date table
- **Excel:** source data

## 📂 Files

| File | Description |
|---|---|
| `Sales_Dashboard.pbix` | Power BI dashboard |
| `Sales_Data.xlsx` | Source data |
| `Sales_Dashboard.png` | Dashboard screenshot |

## ▶️ How to Use

1. Download `Sales_Dashboard.pbix` and open it in Power BI Desktop.
2. Use the slicers to filter the dashboard.
3. To refresh the data, download `Sales_Data.xlsx`, then go to **Transform data > Data source settings > Change Source** and select the file on your computer.
