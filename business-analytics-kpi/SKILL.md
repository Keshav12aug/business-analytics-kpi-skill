
---
name: business-analytics-kpi
description: Analyzes business datasets through exploratory data analysis, data cleaning, KPI calculation, trend analysis, and business insights. Use when a user wants to understand business performance, calculate KPIs, explore sales or operational data, identify trends, or generate a structured analytics report from CSV or Excel data.
---

# Business Analytics & KPI Reporting

## Purpose
Turn raw business datasets into meaningful business insights through structured exploratory data analysis and KPI reporting.

## Instructions

### 1. Understand the Dataset
- Load the provided CSV or Excel dataset.
- Identify the number of rows and columns.
- Review column names and data types.
- Understand what each column represents.
- Identify date, numerical, and categorical columns.

### 2. Data Cleaning
- Check missing values.
- Identify duplicate records.
- Check incorrect or inconsistent data types.
- Identify invalid values and unusual records.
- Standardize date formats and categorical values where necessary.
- Never silently remove records. Explain any changes made.

### 3. Exploratory Data Analysis
- Calculate descriptive statistics.
- Analyze numerical and categorical columns.
- Identify important distributions.
- Explore relationships between relevant variables.
- Identify patterns and unusual observations.

### 4. Calculate Business KPIs

Calculate relevant KPIs based on available columns:

- Total Revenue
- Total Orders
- Average Order Value (AOV)
- Total Customers
- Average Revenue per Customer
- Order Completion Rate
- Cancellation Rate
- Average Delivery Time
- Customer Satisfaction Rating
- Month-over-Month Revenue Growth
- Top Performing Products or Categories
- Revenue Contribution by Category

Only calculate KPIs supported by the available data. Clearly explain formulas and assumptions.

### 5. Trend and Performance Analysis
- Analyze daily, weekly, and monthly trends where possible.
- Compare performance across categories.
- Identify top and bottom performers.
- Highlight growth and declining trends.
- Identify unusual changes in business performance.

### 6. Business Insights
Provide:
- 5 key findings from the analysis.
- Important performance trends.
- Areas requiring improvement.
- 3 practical business recommendations.

Recommendations must be supported by actual dataset findings.

### 7. Final Report Format

Always structure the output as:

1. Executive Summary
2. Dataset Overview
3. Data Cleaning Summary
4. Exploratory Data Analysis
5. Business KPI Summary
6. Trend and Performance Analysis
7. Key Business Insights
8. Recommendations

Use clear tables, percentages, and numerical values wherever appropriate.

## Quality Guidelines
- Always distinguish between line-item records and distinct business transactions.
- Never calculate order count using total dataset rows when a unique order identifier is available.
- Use COUNT DISTINCT(order_id) to calculate total orders.
- Clearly report both total records and distinct orders.
- Never invent data or KPI values.
- Verify calculations before presenting results.
- Clearly state missing information and assumptions.
- Distinguish actual findings from recommendations.
- Keep the report professional, concise, and business-focused.
- Adapt the analysis to the dataset instead of forcing irrelevant KPIs.
