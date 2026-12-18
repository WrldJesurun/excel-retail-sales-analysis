# excel-retail-sales-analysis
An interactive retail sales and inventory intelligence dashboard built using Microsoft Excel, PivotTables, PivotCharts, dynamic KPIs, and slicers.
# Retail Sales & Inventory Intelligence Dashboard

![Microsoft Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Data Analytics](https://img.shields.io/badge/Data_Analytics-4472C4?style=for-the-badge)
![Business Intelligence](https://img.shields.io/badge/Business_Intelligence-17365D?style=for-the-badge)

## Project Overview

This project demonstrates the development of an interactive business intelligence dashboard using Microsoft Excel for Nexus Technologies, a fictional technology retailer.

The dashboard transforms raw product inventory and customer transaction data into meaningful business insights, enabling management to evaluate regional sales performance, product demand, inventory availability, and data quality.

## Dashboard Preview

![Retail Sales Dashboard](Dashboard.png)

## Project Objectives

- Integrate product inventory and customer transaction datasets.
- Automate product information retrieval and transaction validation.
- Analyze revenue across regions and product categories.
- Identify best-selling products and inventory requirements.
- Develop interactive dashboards and dynamic performance metrics.
- Provide actionable, data-driven business recommendations.

## Tools & Technical Skills

| Tool or Function | Application |
|---|---|
| Microsoft Excel | Data analysis and business reporting |
| XLOOKUP & VLOOKUP | Data integration and product retrieval |
| IF & IFERROR | Conditional logic and error handling |
| SUMIFS & COUNTIFS | Conditional aggregation |
| PivotTables | Business performance analysis |
| PivotCharts | Data visualization |
| Slicers | Interactive dashboard filtering |
| GETPIVOTDATA | Dynamic KPI calculations |
| Absolute References | Reusable and consistent formulas |

## Dataset Overview

The project uses simulated retail business data.

| Dataset | Details |
|---|---|
| Product Inventory | 12 products |
| Customer Orders | 15 transactions |
| Sales Regions | Columbia, Charleston, Greenville |
| Product Categories | 5 categories |
| Valid Transactions | 14 |
| Invalid Transactions | 1 |

## Project Methodology

### 1. Data Preparation and Integration

- Organized product inventory and customer transaction data into structured worksheets.
- Connected datasets using unique Product IDs.
- Retrieved product names, categories, prices, suppliers, and available stock using lookup functions.

### 2. Data Validation

- Identified invalid Product IDs using XLOOKUP.
- Implemented conditional logic to flag transactions requiring further investigation.
- Excluded invalid transactions from valid sales calculations.

### 3. Business Analysis

- Calculated transaction revenue and order classifications.
- Analyzed regional sales performance.
- Evaluated product category revenue and sales volume.
- Created automated summary reports using conditional aggregation functions.

### 4. Dashboard Development

- Designed an interactive dashboard with four key performance indicators.
- Created PivotTables and PivotCharts to visualize business performance.
- Implemented slicers for region, product category, and order status.
- Connected KPI calculations to PivotTables using GETPIVOTDATA.

## Key Performance Indicators

The dashboard tracks four primary business metrics:

- Total Revenue
- Valid Customer Orders
- Total Units Sold
- Average Order Value

These metrics respond to connected dashboard filters, allowing users to explore different segments of the business.

## Key Findings

- Charleston generated the highest regional sales revenue.
- Computers represented the leading product category by revenue.
- Wireless Mouse was the best-selling product by quantity, with 13 units sold.
- Greenville generated the lowest regional sales revenue.
- One customer order contained an invalid Product ID (P999), highlighting the importance of automated data validation.

## Business Recommendations

### Optimize Inventory Management

Prioritize inventory availability for high-revenue computer products while maintaining adequate stock of high-volume accessories to support customer demand.

### Improve Regional Sales Performance

Investigate Greenville's lower sales performance by evaluating customer preferences, product demand, and marketing effectiveness.

### Strengthen Data Quality

Implement automated product validation procedures to prevent invalid transactions from affecting business reporting and decision-making.

## Additional Project Features

### PivotTable Reports

Detailed business reports provide supporting analysis of regional revenue, product categories, sales volume, and customer orders.

![PivotTable Reports](PivotTables.png)

### Dynamic Product Search

An interactive product lookup tool allows users to retrieve product information by entering a Product ID.

![Product Search](Product_Search.png)

## Repository Contents

| File | Description |
|---|---|
| Retail_Sales_Inventory_Analysis.xlsx | Complete Excel analytics workbook |
| Dashboard.png | Interactive dashboard preview |
| PivotTables.png | Supporting business reports |
| Product_Search.png | Dynamic product lookup tool |
| README.md | Project documentation |

## How to Use

1. Download the Excel workbook from this repository.
2. Open the workbook using Microsoft Excel.
3. Navigate to the Dashboard worksheet.
4. Use the slicers to explore regional and product performance.
5. Review the supporting PivotTables and management recommendations.
6. Explore the Summary worksheet to use the dynamic product search tool.

For the best experience, use a desktop version of Microsoft Excel that supports PivotTables, slicers, and modern lookup functions.

## Skills Developed

Through this project, I strengthened my abilities in:

- Data analysis and interpretation
- Data integration and validation
- Business intelligence reporting
- Interactive dashboard development
- Data visualization
- Analytical problem-solving
- Business communication
- Data-driven decision-making

## Future Improvements

- Expand the dataset to include historical sales transactions.
- Incorporate Power Query for automated data preparation.
- Integrate SQL for database-driven reporting.
- Recreate the dashboard in Microsoft Power BI.
- Develop an AI-powered reporting agent for automated business insights.

## Author

**Jesurun Marshall**

Information Technology Student | University of South Carolina

Aspiring Data Analyst & Business Intelligence Analyst

---

*This project was developed for educational and professional portfolio purposes using simulated business data.*
