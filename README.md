# Superstore Sales Performance Dashboard

## Project Overview

An interactive, two-page Power BI dashboard designed to analyze retail sales performance, product profitability, regional performance, customer segments, and the relationship between discounts and profitability.

## Tools and Technologies

- Microsoft Excel
- Power BI Desktop
- Power Query
- DAX
- Data Modeling
- GitHub

## Dataset Overview

- **Records:** 9,994
- **Columns:** 21
- **Unique orders:** 5,009
- **Period:** 2014–2017
- **Product categories:** Furniture, Office Supplies, and Technology

## Project Objectives

- Evaluate overall sales and profitability.
- Identify high-performing and underperforming products.
- Analyze regional and customer segment performance.
- Investigate the relationship between discounts and profitability.
- Provide data-driven business recommendations.

## Project Methodology

1. Data inspection, cleaning, and quality validation using Excel.
2. Exploratory data analysis using PivotTables.
3. Data import and data type validation using Power Query.
4. Data modeling with a dedicated Date table and many-to-one relationship.
5. Dynamic KPI calculations using DAX.
6. Interactive dashboard development.
7. Business problem investigation and recommendations.
8. Dashboard validation and interaction testing.

## Dashboard Pages

### 1. Executive Overview

- Total Sales
- Total Profit
- Profit Margin
- Total Orders
- Total Quantity
- Average Order Value
- Monthly sales trends
- Profit by category
- Sales by region
- Sales by customer segment
- Year-over-year sales growth
- Interactive Year, Region, and Segment slicers

![Executive Overview](Executive%20Overview.png)

### 2. Detailed Profitability Analysis

- Profit by subcategory
- Discount versus profit analysis
- Top 10 most profitable products
- Bottom 10 least profitable products
- Interactive regional filtering for product and subcategory profitability analysis
- Cross-filtering and visual interactions

![Detailed Profitability Analysis](Detailed%20Profitability%20Analysis.png)

## Key Performance Indicators

| Metric | Value |
|---|---:|
| Total Sales | $2.30M |
| Total Profit | $286,397 |
| Profit Margin | 12.47% |
| Total Orders | 5,009 |
| Total Quantity | 37,873 |
| Average Order Value | $458.61 |

## Key Business Insights

- Technology generated the highest total profit among the three product categories.
- Furniture recorded a relatively low profit margin of approximately 2.5%.
- Tables generated an overall loss of approximately $17,725.
- Tables achieved a positive profit margin of 18.5% without discounts, compared with a negative profit margin of approximately 63% at a 50% discount.
- West generated the highest sales and total profit.
- Central generated the lowest total profit.
- The Consumer segment generated the highest sales but the lowest total profit among customer segments in Central.
- Two Tenex chair mat products in Central recorded combined losses of approximately $728 while receiving average discounts of 60%.
- Sales grew by 29.47% in 2016 and 20.36% in 2017.

## Business Recommendations

- Review aggressive discounting on loss-making products.
- Establish minimum profitability thresholds for promotional pricing.
- Investigate pricing and discount strategies in the Central region.
- Prioritize profitability improvement within the Furniture category.
- Monitor product-level profit margins alongside sales revenue.

The observed relationship between discounts and losses warrants further investigation into product costs, demand, and pricing before implementing specific discount limits.

## Skills Demonstrated

- Data cleaning and quality validation
- Excel formulas and PivotTables
- Exploratory data analysis
- Power Query
- Data modeling and relationships
- DAX and time intelligence
- KPI development
- Filter context
- Interactive dashboard development
- Root cause investigation
- Business intelligence and data storytelling

## Project File

[Superstore Sales Performance Dashboard (.pbix)](Superstore_Sales_Performance_Dashboard.pbix)

Download the Power BI file and open it using Power BI Desktop to explore the interactive report.

## Conclusion

This project demonstrates an end-to-end data analytics workflow, from inspecting and validating raw data to identifying business problems, developing interactive dashboards, and presenting actionable recommendations.
