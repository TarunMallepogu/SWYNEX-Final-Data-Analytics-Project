# Online Retail Business Performance – Final Case Study

## 1. Executive Summary

This project presents an end-to-end analysis of an online retail business using transaction-level data. The objective was to understand sales performance, customer purchasing behaviour, product performance, and transaction cancellations.

The project covers data cleaning, exploratory data analysis, business insight generation, and interactive dashboard development using Microsoft Power BI.

The final cleaned dataset contains 536,641 records.

## 2. Problem Statement

Retail businesses generate large volumes of transaction data, but raw data alone does not provide clear visibility into business performance.

This project addresses the following business questions:

- What is the overall revenue performance?
- Which months generate the highest revenue?
- Which countries contribute to revenue?
- Which products generate the highest revenue?
- How do customers contribute to business performance?
- What is the financial impact of cancellations?
- How can these findings support better business decisions?

## 3. Dataset Information

**Dataset:** Online Retail

**Domain:** E-commerce / Retail

**Original records:** 541,909

**Cleaned records:** 536,641

**Original columns:** 8

| Column | Description |
|---|---|
| InvoiceNo | Transaction invoice identifier |
| StockCode | Product identifier |
| Description | Product description |
| Quantity | Number of units |
| InvoiceDate | Transaction date and time |
| UnitPrice | Price per unit |
| CustomerID | Customer identifier |
| Country | Customer country |

The dataset covers transactions from December 2010 through December 9, 2011.

## 4. Data Cleaning & Preparation

The raw dataset was inspected for missing values, duplicate records, and data quality issues.

### Cleaning activities

1. Identified 5,268 exact duplicate records.
2. Removed the duplicate records.
3. Retained 536,641 unique records.
4. Filled 1,342 missing product descriptions using matching StockCode descriptions where possible.
5. Assigned "Unknown Description" to the remaining 112 missing descriptions.
6. Retained missing CustomerID values rather than creating artificial customer identifiers.
7. Preserved transaction information for further analysis.

### Final data quality results

- Duplicate records remaining: 0
- Missing product descriptions remaining: 0
- Missing CustomerID values retained: 135,037

## 5. Exploratory Data Analysis

The cleaned dataset was analyzed to understand business performance across multiple dimensions.

### Revenue Analysis

| Metric | Value |
|---|---:|
| Gross Sales Revenue | £10,619,986.68 |
| Cancellation Value | -£893,979.73 |
| Net Revenue | £9,726,006.95 |

Net Revenue was calculated by including both positive sales and negative cancellation transaction values.

### Monthly Performance

November 2011 recorded the highest monthly net revenue of £1,456,145.80.

December 2011 recorded £432,701.06 through December 9. This is a partial month and should not be compared directly with complete months.

### Customer Analysis

Customer analysis focused on positive sales transactions with identified CustomerIDs.

- Identified customers: 4,338 in the EDA analysis.
- Average revenue per identified customer: £2,048.69.
- Average orders per identified customer: 4.27.
- Highest customer revenue: £280,206.02.

### Cancellation Analysis

- Cancellation records: 9,251.
- Unique cancelled invoices: 3,836.
- Cancelled units: -275,560.
- Cancellation value: -£893,979.73.

### Unusual Transaction Pattern

An unusually large positive transaction and its matching negative cancellation were identified:

- Invoice: 581483
- Cancellation invoice: C581484
- Product: PAPER CRAFT, LITTLE BIRDIE
- Quantity: +80,995 and -80,995
- Time difference: 12 minutes
- Net financial impact: £0.00

This pattern was flagged for further investigation rather than assumed to be fraud or an error.

## 6. Power BI Dashboard

An interactive Power BI dashboard was developed to communicate the analysis through visual reporting.

### Dashboard components

- Net Revenue KPI
- Gross Sales KPI
- Identified Customers KPI
- Cancellation Records KPI
- Monthly Revenue Trend
- Country-wise Revenue Analysis
- Top 10 Products by Revenue
- Customer Revenue Analysis
- Cancellation Trend Analysis

### Interactive filters

- Country
- Date Range
- Invoice Type (Sales / Cancellation)

The dashboard allows users to explore business performance dynamically.

**Dashboard:**  
https://github.com/TarunMallepogu/SWYNEX-Interactive-Dashboard

## 7. Key Business Insights

1. The business generated approximately £9.73 million in net revenue.
2. Gross sales were approximately £10.62 million before cancellation adjustments.
3. Cancellation transactions represented a significant financial value of approximately £894,000.
4. November 2011 was the strongest month in terms of net revenue.
5. Customer revenue analysis showed that a relatively small group of customers contributed a substantial share of identified-customer revenue.
6. Unusually large transactions should be reviewed to understand their operational and financial context.

## 8. Business Recommendations

- Monitor cancellation trends regularly to identify recurring issues.
- Investigate unusually large transactions and corresponding cancellations.
- Track monthly revenue to identify seasonal patterns.
- Monitor country-wise revenue to support market planning.
- Analyze high-value customers to improve retention strategies.
- Review product performance to support inventory and sales decisions.

These recommendations are based on observed transaction patterns and should be validated with additional operational context before implementation.

## 9. Tools & Technologies

- Microsoft Excel / Google Sheets
- Python and Google Colab
- Microsoft Power BI
- DAX
- GitHub

## 10. Project Workflow

Raw Dataset → Data Quality Assessment → Data Cleaning → Exploratory Data Analysis → Business Insights → Power BI Dashboard → Final Documentation

## 11. Previous Internship Tasks

- Task 1: [Data Cleaning & Preparation](https://github.com/TarunMallepogu/SWYNEX-Data-Cleaning-Preparation)
- Task 2: [Exploratory Data Analysis](https://github.com/TarunMallepogu/SWYNEX-Exploratory-Data-Analysis)
- Task 3: [Interactive Dashboard](https://github.com/TarunMallepogu/SWYNEX-Interactive-Dashboard)

## 12. Conclusion

This case study demonstrates an end-to-end data analytics workflow, from raw dataset inspection and cleaning to exploratory analysis, business insights, and interactive Power BI reporting.

The project strengthened practical skills in data preparation, analytical thinking, DAX, visualization, and business-focused communication.

**Internship:** SWYNEX Technologies  
**Task:** Final Data Analytics Project – Task 4  
**Domain:** Data Analytics
