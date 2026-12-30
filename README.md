# Sales Analysis Project

## Project Overview

This project analyzes sales data using MySQL, Python, and Power BI. The goal is to organize sales information, prepare it for analysis, and present key business metrics through an interactive dashboard.

The Power BI report included in this project is named Sales Analysis.

## Tools & Technologies

- MySQL – Used to store, manage, and retrieve sales data.
- Python – Used for data handling and preparation before analysis.
- Power BI – Used to build the sales analysis dashboard and visualize business performance.

## Dashboard Overview

The dashboard contains the following visuals and metrics:

| Visual / KPI | Description |

| Sum of Sales | Displays the overall sales value. |
| Average Order Value | Shows the average value per order, based on the report's measure. |
| Unit Sold | Displays the total units sold, based on the report's measure. |
| Sum of Sales by Product | Compares sales across products. |
| Sum of Sales by Category | Shows how sales are distributed across product categories. |
| Sum of Sales by Region | Compares sales performance across regions. |
| Count of Product by Quantity | Displays product counts grouped by quantity. |
| Count of Region by Category | Shows the count of regions across categories. |
| Region slicer | Allows the report to be filtered by region. |

## Project Workflow

1. Data storage – MySQL
   Sales data is stored and managed in MySQL. SQL queries can be used to retrieve the required records for analysis.

2. Data preparation – Python  
   Python is used in the data preparation workflow to work with the retrieved sales data and prepare it for reporting.

3. Data visualization – Power BI  
   The prepared data is used in Power BI to create KPI cards, charts, and a region slicer.

4. Analysis
   The dashboard helps compare sales across products, categories, and regions, and review high-level sales metrics.

## Key Insights the Dashboard Supports

- Review overall sales performance.
- Compare sales contributions by product and category.
- Identify differences in sales across regions.
- Monitor average order value and units sold.
- Filter the report by region for more focused analysis.

## Project File

- `Sales Analysis.pbix` – Power BI report file.

## How to Use

1. Open `Sales Analysis.pbix` in Power BI Desktop.
2. If you want to refresh the report from MySQL, make sure the MySQL connection and required credentials are configured in Power BI or in the data preparation process.
3. Use the region slicer to filter the report.
4. Explore the KPI cards and charts to analyze sales performance.

## Notes

- The available Power BI report confirms the dashboard visuals and fields described above.
- The exact MySQL database name, table names, Python scripts/libraries, data-cleaning steps, and connection configuration are not documented in the report file. Add those details here if you want this README to describe the implementation precisely.
