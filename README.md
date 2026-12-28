
# Capstone 3 – EmporiUm Sales Analysis with Power BI

**Author:** David Silva  
**Program:** Year Up United – Data Analytics  
**Tools:** Power BI, Power Query, DAX, Excel, GitHub

## Project Overview

This project analyzes four years of sales data for EmporiUm, a virtual student bookstore operating through physical retail locations and an online storefront.

The objective is to develop an interactive Power BI report that provides management with actionable insights into sales trends, product performance, and revenue distribution. My assigned territory focuses on Colorado in-store sales and online sales allocated to the West region.

## Project Objectives

- Analyze sales trends over the four-year reporting period.
- Evaluate sales performance across product categories.
- Examine the geographic distribution of sales.
- Identify top-selling general audience books and their authors, excluding textbooks.
- Provide insights that support data-driven business decisions.

## Data Cleaning and Transformation

Power Query was used to prepare and restructure the source data through the following processes:

- Removing unnecessary columns and null values.
- Separating unrelated datasets into individual queries.
- Merging management, state, and regional information.
- Disabling the loading of intermediate queries.
- Organizing and standardizing table and column names.

## Data Modeling

The relational data model connects sales data with supporting dimension tables, including products, inventory categories, store locations, and management information.

A shared Date dimension was created to support consistent time-based analysis across online and in-store sales. DAX measures were developed to calculate revenue across both sales channels.

## Power BI Report

The report is designed to include:

- Sales trends over time.
- Revenue by product category.
- Geographic sales distribution.
- Top-selling books and their authors.
- Interactive filters for exploring sales performance.

## Project Files

| File | Description |
|---|---|
| `Silva_capstone3.pbix` | Power BI report and relational data model |
| `Capstone3_Sample_Sales.xlsx` | Source sales dataset |
| `README.md` | Project documentation |

## Video Demonstration

[Project demonstration – Link coming soon]

## Conclusion

This project demonstrates the application of data cleaning, transformation, relational data modeling, DAX calculations, and interactive data visualization to a realistic business scenario. The report is intended to help EmporiUm management better understand sales performance, identify opportunities for growth, and make informed business decisions.
