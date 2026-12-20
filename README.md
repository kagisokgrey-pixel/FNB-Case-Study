
# FNB Sales Case Study – Sales Performance & Profitability Analytics

**Author:** Kagiso Matenchi  
**Project Type:** Business Intelligence & Data Analytics  
**Industry:** Retail  
**Analysis Period:** 30 December 2013 – 16 November 2016  

---

## 1. Project Overview

This project investigates the sales performance, pricing behaviour, profitability and promotional effectiveness of a single product sold at a large retail store.

The simulated dataset consists of 1,053 daily trading records containing sales revenue, cost of sales and quantities sold.

The primary objective is to transform historical sales data into actionable business insights that support data-driven pricing, promotional planning and profitability improvement.

The project demonstrates an end-to-end analytics workflow, from project planning, data preparation and SQL analysis to interactive dashboard development, business recommendations and stakeholder presentation.

## 2. Business Objectives

The analysis addresses the following business questions:

- What is the daily selling price per unit?
- What is the average selling price of the product?
- What is the daily gross profit margin?
- Is gross profit margin mathematically equivalent when calculated on a per-unit basis?
- How does demand respond to changes in product pricing?
- What is the price elasticity of demand during selected promotional periods?
- Do promotional discounts improve sales performance and profitability?
- How do trading patterns differ across years, months, weekdays and weekends?
- What strategies could improve overall product profitability?

## 3. Dataset Overview

| Attribute | Description |
|---|---|
| Dataset | Simulated retail sales data |
| Analysis period | December 2013 – November 2016 |
| Observations | 1,053 trading days |
| Granularity | Daily aggregated sales |
| Product scope | Single product |
| Store scope | Single retail store |
| Currency | South African Rand (ZAR) |

### Original Variables

- Date
- Sales
- Cost of Sales
- Quantity Sold

### Engineered Variables

- Selling price per unit
- Cost per unit
- Gross profit
- Gross profit margin
- Gross profit margin per unit
- Year
- Month
- Week of year
- Day of week
- Weekend indicator
- Rolling average selling price
- Rolling average quantity sold
- Price change percentage
- Quantity spike percentage
- Promotional candidate indicator

## 4. Project Methodology

### 4.1 Project Planning

Defined the business objectives, analytical requirements, project milestones and reporting deliverables using Miro and a project Gantt chart.

### 4.2 Data Cleaning and Validation

- Checked for missing values and duplicate dates.
- Validated numerical fields and date formats.
- Checked for invalid sales, cost and quantity values.
- Prepared a structured dataset for analysis and dashboard development.

### 4.3 Feature Engineering

Developed financial, pricing and calendar-based variables using Excel and Databricks SQL.

Potential promotional days were identified when:

- Selling price decreased by more than 5% relative to its preceding 14-day rolling average.
- Quantity sold increased by more than 10% relative to its preceding 14-day rolling average.

This approach identified 128 potential promotional days and 925 other trading days.

The promotional indicator is an analytical proxy rather than an independently verified promotion calendar.

### 4.4 Exploratory Data Analysis

Conducted exploratory analysis covering:

- Annual and monthly sales performance
- Gross profit and profitability trends
- Selling price and unit cost
- Sales and quantity seasonality
- Weekday versus weekend trading performance
- Promotional versus non-promotional performance
- Correlation analysis
- Price elasticity of demand

### 4.5 Price Elasticity Analysis

Selected three sustained promotional candidate periods and compared their average daily selling prices and quantities against non-promotional observations within the preceding 30 calendar days.

The resulting elasticity estimates were used to assess observed price sensitivity and the relationship between discounting, demand and profitability.

### 4.6 Business Intelligence and Reporting

Developed interactive dashboards using:

- Microsoft Excel
- Google Looker Studio
- Microsoft Power BI
- Databricks AI/BI Dashboards
- Lovable

A Databricks Genie data agent was also developed to support natural-language exploration and cross-check analytical findings.

## 5. Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Sales | R186,909,828.26 |
| Total Cost of Sales | R194,026,109.45 |
| Total Quantity Sold | 5,279,872 |
| Total Gross Profit | -R7,116,281.19 |
| Overall Gross Profit Margin | -3.81% |
| Weighted Average Selling Price | R35.40 |
| Weighted Average Unit Cost | R36.75 |
| Average Gross Loss per Unit | -R1.35 |
| Average Daily Selling Price | R37.07 |
| Average Daily Gross Profit Margin | -0.87% |

## 6. Key Findings and Business Insights

### 6.1 Overall Financial Performance

The product generated approximately R186.91 million in sales, but incurred R194.03 million in cost of sales.

This resulted in a gross loss of R7.12 million and an overall gross profit margin of -3.81%.

Although more than 5.27 million units were sold, the weighted average unit cost exceeded the weighted average selling price by approximately R1.35.

**Business implication:** High sales volumes alone do not guarantee profitability. Pricing and cost management require greater attention.

### 6.2 Annual Profitability

| Year | Total Sales | Gross Profit | Gross Profit Margin |
|---|---:|---:|---:|
| 2013* | R0.52m | -R0.01m | -2.44% |
| 2014 | R75.41m | -R2.27m | -3.00% |
| 2015 | R64.02m | -R3.90m | -6.09% |
| 2016* | R46.95m | -R0.94m | -2.00% |

*2013 and 2016 represent incomplete calendar years.*

2015 recorded the largest annual gross loss. Profitability improved during 2016, although the overall weighted margin remained negative.

Four of the last five months recorded positive gross profit, suggesting an improvement in unit economics towards the end of the observed period.

### 6.3 Pricing and Unit Economics

- Minimum daily selling price: R30.70
- Maximum daily selling price: R43.81
- Simple average daily selling price: R37.07
- Volume-weighted average selling price: R35.40
- Volume-weighted average unit cost: R36.75

The difference between the simple and weighted average selling prices indicates that larger quantities tended to be sold at lower prices.

### 6.4 Trading Behaviour and Seasonality

Saturday and Friday recorded the strongest average daily sales performance.

- Saturday average daily sales: approximately R279,047
- Friday average daily sales: approximately R245,314
- Average weekend daily sales: R208,609
- Average weekday daily sales: R165,109

Weekend daily sales were approximately 26.3% higher than weekday daily sales.

However, weekend gross profit margins were weaker, highlighting a trade-off between sales activity and profitability.

### 6.5 Promotional Performance

| Metric | Non-Promotional Candidates | Promotional Candidates |
|---|---:|---:|
| Trading Days | 925 | 128 |
| Average Daily Sales | R164,891 | R268,635 |
| Average Daily Quantity Sold | 4,635 | 7,754 |
| Average Daily Selling Price | R37.34 | R35.11 |
| Average Daily Gross Profit | -R4,739 | -R21,352 |
| Weighted Gross Profit Margin | -2.87% | -7.95% |

Promotional candidate days recorded:

- 62.9% higher average daily sales.
- 67.3% higher average daily quantities sold.
- Approximately 6% lower average daily selling prices.
- Significantly larger average daily gross losses.

Although promotional candidate days represented only 12.2% of trading days, they accounted for approximately 38.4% of the overall gross loss.

**Business implication:** The observed discounts were associated with increased demand but weaker profitability.

### 6.6 Price Elasticity of Demand

Three promotional candidate periods were evaluated.

| Promotional Period | Price Change | Demand Change | Elasticity |
|---|---:|---:|---:|
| 24 May – 3 June 2016 | -9.86% | +52.50% | -5.32 |
| 23 September – 2 October 2015 | -11.97% | +170.81% | -14.27 |
| 22–30 January 2016 | -15.19% | +147.68% | -9.72 |

All three promotional periods demonstrated highly elastic observed demand, with absolute elasticity estimates exceeding one.

However, average daily gross profit deteriorated during every selected promotional period.

These estimates demonstrate observed price sensitivity within the selected periods but do not independently establish a causal relationship.

### 6.7 Correlation Analysis

| Variables | Pearson Correlation |
|---|---:|
| Selling Price vs Quantity Sold | -0.62 |
| Selling Price vs Gross Profit Margin | +0.64 |
| Quantity Sold vs Gross Profit Margin | -0.60 |

Higher selling prices were associated with lower quantities sold and stronger daily gross profit margins.

These relationships reinforce the importance of balancing demand generation with profitability. Correlation alone does not establish causation.

## 7. Business Recommendations

### 7.1 Optimise Promotional Discounts

Test shallower promotional discounts of approximately 5–7% and evaluate their impact on sales volumes, revenue and incremental gross profit.

### 7.2 Implement Minimum Margin Thresholds

Establish pricing controls based on unit cost and minimum acceptable gross profit margins to reduce loss-making sales.

### 7.3 Improve Inventory Planning

Align inventory availability with strong trading periods, particularly Fridays and Saturdays.

### 7.4 Monitor Promotional Effectiveness

Evaluate promotional campaigns using profitability measures alongside revenue and quantity sold.

### 7.5 Strengthen Promotional Measurement

Capture confirmed promotional dates, campaign costs and relevant operational variables to support more reliable estimates of promotional effectiveness.

### 7.6 Enable Continuous Performance Monitoring

Use interactive dashboards and the Databricks Genie data agent to monitor financial performance, investigate anomalies and support business decision-making.

## 8. Dashboard Design

The business intelligence dashboards are organised around five analytical areas:

| Page | Analytical Focus |
|---|---|
| Executive Overview | Core financial and sales KPIs |
| Sales & Profitability Analysis | Monthly and annual financial trends |
| Pricing & Trading Behaviour | Unit economics and trading patterns |
| Promotional Performance | Promotional and non-promotional comparisons |
| Promotional Price Elasticity | Price sensitivity and promotional profitability |

Interactive filters support analysis by:

- Year
- Month
- Day of week
- Weekend status
- Promotional status

A consistent teal-inspired corporate theme was applied across the main dashboards to improve readability and visual consistency.

## 9. Tools and Technologies

| Tool | Application |
|---|---|
| Microsoft Excel | Data preparation, pivot tables, pivot charts, slicers and dashboard development |
| Databricks SQL | Data validation, feature engineering, aggregation and analytical queries |
| Databricks AI/BI | Interactive dashboard development |
| Databricks Genie | Natural-language data exploration and analytical validation |
| Microsoft Power BI | DAX calculations, data modelling and interactive dashboards |
| Google Looker Studio | Interactive business intelligence reporting |
| Microsoft PowerPoint | Stakeholder presentation and recommendations |
| Lovable | Interactive web-based analytics dashboard |
| Miro | Project planning and analytical workflow design |
| Canva | Project Gantt chart development |
| GitHub | Project documentation and portfolio management |

## 10. Project Deliverables

- Project planning documentation
- Project Gantt chart
- Raw and cleaned sales datasets
- SQL analytical scripts
- Excel dashboard with pivot tables and slicers
- Looker Studio dashboard
- Power BI dashboard
- Databricks AI/BI dashboard
- Databricks Genie data agent methodology
- Interactive web dashboard
- Final PowerPoint presentation
- Business insights and recommendations

## 11. Skills Demonstrated

### Data Analytics

- Data cleaning and validation
- Exploratory data analysis
- Feature engineering
- Correlation analysis
- Price elasticity analysis
- Financial performance analysis

### Technical Skills

- SQL
- DAX
- Excel
- Data modelling
- Business intelligence
- Data visualisation
- Dashboard development

### Business Skills

- Business problem definition
- Project planning
- KPI development
- Analytical storytelling
- Data-driven business recommendations
- Stakeholder communication

## 12. Project Limitations

- The dataset is simulated and represents a single product at one retail store.
- Promotional periods are inferred from observed pricing and demand patterns.
-Other factors affecting demand, including competitor pricing and customer demographics, are unavailable.
- Gross profit excludes other operating expenses and therefore cannot be interpreted as net profit.
- Estimated price elasticity may be influenced by seasonality, selection effects and other unobserved factors.

## 13. Conclusion

The analysis demonstrates that increasing sales volumes does not necessarily improve financial performance.

Despite generating R186.91 million in revenue, the product incurred a gross loss of R7.12 million due to cost of sales exceeding revenue.

Promotional candidate periods were associated with higher demand but significantly weaker gross profitability.

The findings highlight the importance of optimising promotional pricing, managing unit costs and monitoring profitability alongside sales growth.

This project demonstrates the ability to combine statistical analysis, financial reasoning, SQL and business intelligence tools to transform raw data into meaningful business insights.



---

**Developed by Kagiso Matenchi**

Mathematical Sciences | Mathematical Statistics | Data Analytics | Business Intelligence | Quantitative Analysis

*This project is an independent educational portfolio case study using simulated data. It does not represent the actual financial performance of FNB.*
