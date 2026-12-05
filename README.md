# Sales Performance Analysis Dashboard (2025)

An interactive Sales Performance Analysis Dashboard built using **Microsoft Excel 2021** to analyze sales, profit, regional performance, product categories, and monthly trends.

## Project Overview

This project analyzes 800 cleaned sales records from 2025 to identify business trends and provide meaningful insights through an interactive Excel dashboard.

## Tools & Technologies

- Microsoft Excel 2021
- PivotTables and PivotCharts
- Excel formulas
- Slicers
- Data Cleaning and Data Analysis
- Data Visualization

## Data Cleaning & Preparation

- Removed 8 duplicate records.
- Handled missing values in City and Payment Mode.
- Cleaned customer names using TRIM.
- Standardized region names using PROPER and TRIM.
- Created calculated columns for Revenue, Total Cost, and Profit.

## Methodology

The analysis was performed using the following Excel formulas:

| Metric | Formula | Purpose |
|---|---|---|
| Revenue | Quantity × Unit Price × (1 − Discount) | Calculates revenue after discount |
| Total Cost | Quantity × Unit Cost | Calculates the total product cost |
| Profit | Revenue − Total Cost | Calculates profit from sales |

After calculating these values, PivotTables and PivotCharts were used to analyze regional performance, sales channels, sub-categories, and monthly revenue.

## Key Performance Indicators (KPIs)

| Metric | Result |
|---|---:|
| Total Revenue | ₹3,65,31,699 |
| Total Profit | ₹72,12,354 |
| Total Orders | 800 |
| Total Quantity Sold | 3,595 |
| Profit Margin | 19.74% |

## Dashboard Preview

![Sales Performance Dashboard](screenshots/dashboard.png)

## Key Business Insights

- **Top Performing Region:** East generated the highest revenue and profit.
- **Top Sales Channel:** Retail Store recorded the highest revenue.
- **Top Sub-Category:** Laptop generated the highest revenue.
- **Best Performing Month:** July recorded the highest monthly revenue.
- **Overall Profit Margin:** Approximately 19.74%.

## Interactive Dashboard Features

- KPI cards displaying key business metrics.
- Revenue and profit analysis by region.
- Sales channel performance comparison.
- Sub-category revenue analysis.
- Monthly revenue trend visualization.
- Interactive slicers for Region, Category, Sales Channel, and Payment Mode.

## Repository Contents

- `Sales_Performance_Analysis_2025.xlsx` – Excel workbook containing the analysis and dashboard.
- `screenshots/dashboard.png` – Dashboard screenshot.

## Project Objective

The objective of this project is to demonstrate practical skills in Excel data cleaning, data analysis, business insights, PivotTables, PivotCharts, and interactive dashboard development.
