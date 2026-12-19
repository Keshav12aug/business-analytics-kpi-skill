# Business Analytics & KPI Reporting Skill 🍕📊

A reusable AI skill designed to transform raw business datasets into meaningful business insights through Exploratory Data Analysis (EDA), data quality validation, KPI calculations, trend analysis, and business performance reporting.

The skill provides a structured and repeatable analytics workflow that can be reused across different business datasets.

## 🎯 Project Objective

The objective is to create a reusable AI-powered analytics workflow that reduces repetitive instructions and produces consistent, accurate, and business-focused reports.

Instead of manually explaining every analysis step, users can provide a dataset and let the skill guide the AI through the complete analytical process.

## ✨ Key Features

- Dataset inspection and profiling
- Missing value and duplicate detection
- Data type validation and cleaning
- Exploratory Data Analysis (EDA)
- Business KPI calculations
- Revenue and sales performance analysis
- Daily, weekly, and monthly trend analysis
- Growth rate calculations
- Top and bottom product performance
- Anomaly identification
- Business insights and actionable recommendations

## 📈 Supported Business KPIs

The skill calculates relevant KPIs based on available dataset columns.

| KPI | Calculation |
|---|---|
| Total Revenue | Sum of sales amount |
| Total Orders | Distinct order count |
| Total Customers | Distinct customer count |
| Average Order Value | Revenue / Total Orders |
| Total Quantity Sold | Sum of quantity |
| Revenue Growth | Period-over-period growth |
| Cancellation Rate | Cancelled Orders / Total Orders |
| Average Delivery Time | Average delivery duration |
| Customer Satisfaction | Average customer rating |
| Category Contribution | Category Revenue / Total Revenue |

Not every KPI applies to every dataset. The skill avoids calculating unsupported metrics.

## 🔍 Analysis Workflow

1. **Dataset Inspection:** Understand dataset dimensions, columns, and data types.
2. **Data Quality:** Identify missing values, duplicates, invalid records, and inconsistencies.
3. **Data Cleaning:** Apply appropriate corrections while documenting changes.
4. **Exploratory Analysis:** Examine distributions, patterns, and relationships.
5. **KPI Calculation:** Calculate relevant business metrics using verified formulas.
6. **Trend Analysis:** Identify performance changes across available time periods.
7. **Business Insights:** Highlight important findings and performance gaps.
8. **Recommendations:** Provide practical, data-supported business recommendations.

## 🧪 Real-World Test: Domino's Pizza Sales

The first test run was performed using a Domino's Pizza Sales Excel dataset covering January–December 2015.

### Dataset Overview

| Metric | Result |
|---|---:|
| Total Records | 48,620 |
| Total Columns | 12 |
| Distinct Orders | 21,350 |
| Total Pizzas Sold | 49,574 |
| Missing Values | 0 |
| Duplicate Rows | 0 |
| Analysis Period | 2015 |

### Key KPI Results

| KPI | Result |
|---|---:|
| Total Revenue | $817,860.05 |
| Total Orders | 21,350 |
| Total Pizzas Sold | 49,574 |
| Average Order Value | $38.31 |
| Average Pizzas per Order | 2.32 |

### Key Business Findings

- Classic pizza category generated the highest revenue at $220,053.10.
- Large pizzas contributed approximately 45.89% of total revenue.
- July recorded the highest monthly revenue at $72,557.90.
- Friday was the strongest weekday by revenue.
- 12 PM was the highest-revenue ordering hour.
- November recorded the strongest positive monthly revenue growth at 9.95%.

### Data Quality Validation

The first run checked:

- Missing values
- Exact duplicate records
- Duplicate line-item identifiers
- Invalid or non-positive quantities
- Invalid pricing values
- Revenue calculation consistency
- Date and time parsing

The checks reported no issues under the validation rules applied.

### Business Recommendations

1. Plan staffing and kitchen capacity around peak lunch hours and Friday demand.
2. Review product performance and menu placement using sales volume and revenue.
3. Investigate weaker sales periods and test targeted promotional offers.

**Important:** Revenue represents recorded sales, not profit. The dataset does not contain cost or margin information, so profitability cannot be established.

## 🔄 Skill Improvement Process

The skill is designed to improve through repeated testing.

After the first Domino's test, an additional quality guideline was introduced:

- Distinguish line-item records from distinct business transactions.
- Never calculate order count using total dataset rows when an order identifier is available.
- Use distinct order identifiers to calculate total orders.
- Report total records and distinct orders separately.

This improvement helps prevent incorrect order-count calculations in datasets containing multiple items per transaction.

## 🛠️ How to Use

1. Download or copy the `SKILL.md` file.
2. Place it in a compatible AI tool's skill directory or load it using the tool's supported skill mechanism.
3. Provide a CSV or Excel business dataset.
4. Ask the AI to perform EDA and KPI analysis.
5. Review the generated report and verify important calculations.

## 📁 Repository Structure

```text
business-analytics-kpi-skill/
│
├── README.md
│
└── business-analytics-kpi/
    └── SKILL.md
```

## 🚀 Future Improvements

- Test the skill on additional business datasets.
- Improve anomaly detection and validation rules.
- Expand KPI coverage for different industries.
- Improve consistency of business reporting.
- Test the skill across multiple compatible AI tools.

## 👨‍💻 Author

**Keshav Dubey**

GitHub: https://github.com/Keshav12aug

Repository: https://github.com/Keshav12aug/business-analytics-kpi-skill

---

*Built to make business analytics more consistent, reusable, and accessible through AI.*
