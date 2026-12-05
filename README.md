# SWYNEX – Final Data Analytics Project

## Online Retail Business Performance & Insights

An end-to-end Data Analytics Case Study developed as part of the **SWYNEX Data Analyst Internship – Task 4**.

This project combines data cleaning, exploratory data analysis, business insights, and interactive Power BI dashboard development using an Online Retail dataset.

## Project Objectives

- Clean and prepare raw retail transaction data.
- Identify data quality issues and handle duplicates and missing values.
- Analyze revenue, products, customers, countries, and cancellations.
- Build an interactive Power BI dashboard.
- Translate analytical findings into actionable business insights.

## Dataset Overview

- **Dataset:** Online Retail
- **Original Records:** 541,909
- **Final Cleaned Records:** 536,641
- **Original Columns:** 8
- **Domain:** E-commerce / Retail Analytics

### Dataset Columns

InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice, CustomerID, Country.

## Data Cleaning & Preparation

- Identified and removed 5,268 exact duplicate records.
- Retained 536,641 unique transaction records.
- Filled missing product descriptions using matching StockCode descriptions where possible.
- Used "Unknown Description" where a reliable description was unavailable.
- Retained missing CustomerID values instead of inventing customer identities.
- Created a cleaned dataset for further analysis.

## Exploratory Data Analysis

The analysis examined:

- Overall sales and revenue performance.
- Monthly revenue trends.
- Product and country performance.
- Customer purchasing patterns.
- Cancellation transactions and their financial impact.
- Unusual high-value transaction patterns.

## Key Business Findings

| Metric | Result |
|---|---:|
| Gross Sales Revenue | £10,619,986.68 |
| Cancellation Value | -£893,979.73 |
| Net Revenue | £9,726,006.95 |
| Positive Sales Records | 526,054 |
| Cancellation Records | 9,251 |
| Cancelled Units | -275,560 |

November 2011 recorded the highest monthly net revenue. December 2011 contains data only through December 9, so it represents a partial month.

## Power BI Dashboard

An interactive dashboard was developed with:

- Net Revenue and Gross Sales KPIs
- Identified Customers and Cancellation Records KPIs
- Monthly Revenue Trend
- Country-wise Revenue Analysis
- Top 10 Products by Revenue
- Customer Revenue Analysis
- Cancellation Analysis
- Country, Date Range, and Invoice Type slicers

**Dashboard Repository:**  
https://github.com/TarunMallepogu/SWYNEX-Interactive-Dashboard

## Tools & Technologies

- Microsoft Excel / Google Sheets
- Python and Google Colab
- Microsoft Power BI
- DAX
- GitHub

## Project Workflow

1. Data understanding
2. Data cleaning and preparation
3. Exploratory data analysis
4. Business insight generation
5. Interactive dashboard development
6. Documentation and presentation

## Previous Internship Tasks

- [Task 1 – Data Cleaning & Preparation](https://github.com/TarunMallepogu/SWYNEX-Data-Cleaning-Preparation)
- [Task 2 – Exploratory Data Analysis](https://github.com/TarunMallepogu/SWYNEX-Exploratory-Data-Analysis)
- [Task 3 – Interactive Dashboard](https://github.com/TarunMallepogu/SWYNEX-Interactive-Dashboard)

## Conclusion

This project demonstrates an end-to-end analytical workflow, from preparing raw transaction data to developing an interactive business intelligence dashboard.

It strengthened practical skills in data preparation, exploratory analysis, DAX, data visualization, and business-focused reporting.

---

**Internship:** SWYNEX Technologies  
**Project:** Final Data Analytics Project – Task 4  
**Domain:** Data Analytics
