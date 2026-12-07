# TechMart India – Sales & Order Performance Dashboard

## Project Overview

The **TechMart India Sales & Order Performance Dashboard** is an interactive Excel analytics project designed to analyse sales performance, product revenue, warehouse performance and order status.

The project demonstrates how raw business data can be transformed into meaningful insights using Microsoft Excel and Power Query.

## Tools & Technologies

- Microsoft Excel
- Power Query (ETL and data cleaning)
- PivotTables
- PivotCharts
- Excel formulas
- Interactive Slicers
- Data visualisation and business analysis

## Project Objectives

- Clean and standardise raw sales data.
- Identify and investigate missing values and duplicate order IDs.
- Analyse revenue by product, category and warehouse.
- Calculate important business KPIs.
- Evaluate order status and operational performance.
- Build an interactive dashboard for business decision-making.

## Data Cleaning & Preparation

Power Query was used to perform data preparation, including:

- Identifying missing values across multiple columns.
- Investigating repeated Order_ID records.
- Standardising text values and inconsistent formatting.
- Validating column data types.
- Cleaning and validating order dates.
- Retaining missing values where reliable source information was unavailable.

**Data quality note:** Two records contain missing Quantity values. Their revenue could not be reliably calculated and was excluded from the available-record AOV calculation. The repeated Order_ID was retained because the two records contained different details and each row represented a complete order.

## Key Performance Indicators (KPIs)

| Metric | Result |
|---|---:|
| Total Revenue | ₹10,62,960 |
| Average Order Value (48 valid records) | ₹22,145 |
| Total Quantity (known values) | 141 |
| Order Records | 50 |

*Customer count should be validated using distinct Customer_ID values before reporting it as a unique-customer KPI.*

## Key Analysis & Findings

### 1. Revenue by Warehouse

| Warehouse | Revenue |
|---|---:|
| Hyderabad | ₹3,85,120 |
| Bangalore | ₹3,43,570 |
| Chennai | ₹3,34,270 |

**Finding:** Hyderabad recorded the highest revenue among the three warehouses.

### 2. Revenue by Product

| Product | Revenue |
|---|---:|
| Laptop | ₹8,27,200 |
| Monitor | ₹1,09,200 |
| Printer | ₹68,200 |
| Keyboard | ₹26,350 |
| Mouse | ₹23,650 |
| USB Cable | ₹8,360 |

**Finding:** Laptops generated the highest product revenue, contributing approximately 77.8% of total revenue.

### 3. Revenue by Category

- Electronics: ₹9,36,400
- Accessories: ₹1,26,560

**Finding:** Electronics contributed the majority of total revenue.

### 4. Order Status Analysis

| Order Status | Orders |
|---|---:|
| Delivered | 26 |
| Pending | 10 |
| Shipped | 10 |
| Cancelled | 3 |
| Returned | 1 |
| **Total** | **50** |

**Finding:** Delivered orders accounted for 52% of all order records.

## Business Recommendations

1. **Prioritise Laptop Inventory:** Laptops contribute approximately 77.8% of revenue. Maintain sufficient stock and monitor product demand across warehouses.

2. **Improve Order Fulfilment:** Investigate the 10 pending orders and identify opportunities to reduce fulfilment delays, cancellations and returns.

3. **Strengthen Warehouse Performance:** Analyse Hyderabad's revenue performance and identify successful practices that can be replicated in Bangalore and Chennai.

## Dashboard Features

- Interactive Warehouse slicer
- Category slicer
- Order Status slicer
- Product slicer
- KPI summary cards
- Revenue by Warehouse chart
- Revenue by Product chart
- Order Status chart
- Revenue by Category chart

## Skills Demonstrated

- Data cleaning and transformation
- Missing-value and duplicate investigation
- Excel formulas and calculations
- PivotTable analysis
- PivotChart development
- Interactive dashboard creation
- KPI reporting
- Business insights and recommendations

## Conclusion

This project demonstrates the use of Microsoft Excel as an end-to-end data analysis tool, from raw data preparation to interactive dashboard development.

It highlights how data analysis can help businesses understand revenue performance, monitor operational metrics and make more informed decisions.

---

**Project:** TechMart India – Sales & Order Performance Dashboard  
**Tool:** Microsoft Excel  
**Focus:** Data Analytics | Business Intelligence | Sales Performance Analysis
