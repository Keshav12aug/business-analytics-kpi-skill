# Business Analytics & KPI Reporting Skill 📊

An AI-powered reusable skill that transforms raw business datasets into structured Exploratory Data Analysis (EDA), business KPI reports, performance insights, and actionable recommendations.

Built to make repetitive business analytics workflows consistent, reliable, and reusable across different industries.

## 🎯 Project Objective

Create a reusable AI skill that can independently guide an AI assistant through a complete business analytics workflow without requiring users to repeatedly explain analysis instructions.

The skill supports different business datasets and adapts its KPIs and analysis to the available data.

## ✨ Key Features

- Automated dataset inspection and profiling
- Missing value and duplicate detection
- Data quality validation
- Exploratory Data Analysis (EDA)
- Business KPI calculations
- Revenue and profit analysis
- Product and category performance
- Regional and customer segmentation
- Monthly and yearly trend analysis
- Growth calculations
- Business insights and recommendations

## 📈 Supported KPIs

| KPI | Calculation |
|---|---|
| Total Revenue | Sum of revenue |
| Total Profit | Sum of profit |
| Total Orders | Distinct order count |
| Total Customers | Distinct customer count |
| Average Order Value | Revenue / Orders |
| Profit Margin | Profit / Revenue × 100 |
| Total Quantity | Sum of quantity |
| Revenue Growth | Period-over-period growth |
| Cancellation Rate | Cancelled Orders / Total Orders × 100 |

KPIs are selected according to available dataset fields. Unsupported metrics are not invented.

## ⚙️ Analysis Workflow

1. Dataset inspection
2. Data quality assessment
3. Data cleaning and validation
4. Exploratory Data Analysis
5. Business KPI calculation
6. Category and product performance analysis
7. Trend and growth analysis
8. Business insights
9. Actionable recommendations

## 🧪 Real-World Testing

The skill was tested on two different business datasets to evaluate its reusability and analytical consistency.

### Test 1: Domino's Pizza Sales

**Industry:** Food & Restaurant Analytics

Dataset: Domino's Pizza Sales (2015)

**Dataset Overview**

| Metric | Result |
|---|---:|
| Total Records | 48,620 |
| Columns | 12 |
| Distinct Orders | 21,350 |
| Pizzas Sold | 49,574 |
| Missing Values | 0 |
| Duplicate Rows | 0 |

**Key KPIs**

| KPI | Result |
|---|---:|
| Total Revenue | $817,860.05 |
| Total Orders | 21,350 |
| Total Pizzas Sold | 49,574 |
| Average Order Value | $38.31 |
| Pizzas per Order | 2.32 |

**Key Findings**

- Classic pizza category generated the highest revenue.
- Large pizza size contributed the highest revenue.
- July recorded the highest monthly revenue.
- Friday was the strongest weekday by revenue.
- 12 PM was the highest-revenue ordering hour.

**Business Recommendations**

- Improve staffing around peak ordering hours.
- Review best-selling and underperforming pizza categories.
- Use sales trends to plan targeted promotions.

### Test 2: Sample Superstore Sales

**Industry:** Retail & E-commerce Analytics

Dataset: Sample Superstore Sales

**Dataset Overview**

| Metric | Result |
|---|---:|
| Total Records | 9,994 |
| Columns | 21 |
| Distinct Orders | 5,009 |
| Unique Customers | 793 |
| Missing Values | 0 |
| Duplicate Rows | 0 |

**Key KPIs**

| KPI | Result |
|---|---:|
| Total Sales | $2,297,200.86 |
| Total Profit | $286,397.02 |
| Total Orders | 5,009 |
| Average Order Value | $458.61 |
| Profit Margin | 12.47% |

**Key Findings**

- Technology generated the highest category sales.
- West region generated the highest regional sales.
- Office Supplies generated the highest category profit.
- Tables recorded an overall loss.
- Loss-making transactions highlighted opportunities for pricing and discount review.

**Business Recommendations**

- Review pricing and discount strategies for loss-making products.
- Improve regional sales and profitability monitoring.
- Focus on profitable categories and product segments.

## 🔄 Skill Improvement Through Testing

Testing helped identify an important requirement concerning transaction-level calculations.

The following quality guidelines were added to `SKILL.md`:

- Distinguish line-item records from distinct business transactions.
- Never use total dataset rows as order count when a unique order identifier is available.
- Calculate orders using distinct order identifiers.
- Report total records and distinct orders separately.
- Verify calculations before presenting results.

The skill also emphasizes transparent assumptions, data-supported recommendations, and avoiding invented KPI values.

## 📁 Repository Structure

```text
business-analytics-kpi-skill/
│
├── README.md
│
├── business-analytics-kpi/
│   └── SKILL.md
│
├── Dominos_Pizza_Sales_EDA_Business_KPI_Report.docx
│
└── Superstore_EDA_Report.docx
```

## 🛠️ How to Use

1. Copy or download `SKILL.md`.
2. Load it into a compatible AI tool that supports reusable skills.
3. Upload a business dataset in CSV or Excel format.
4. Request EDA and business KPI analysis.
5. Review the generated report and validate important calculations.

## 🚀 Future Scope

- Expand testing across additional industries.
- Improve automated anomaly detection.
- Add more industry-specific KPIs.
- Improve reporting consistency.
- Expand compatibility with AI coding assistants.

## 👨‍💻 Author

**Keshav Dubey**

GitHub: https://github.com/Keshav12aug

Repository: https://github.com/Keshav12aug/business-analytics-kpi-skill

---

**Project Status:** Two real-world dataset test runs completed.

*Making business analytics more consistent, reusable, and accessible through AI.*
