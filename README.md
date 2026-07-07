# Credit Card Financial Analysis Dashboard

## 📊 Project Overview
This project is an end-to-end Power BI analytics solution built to analyze credit card customer behavior and transaction trends for a financial services organization. It consists of two interactive dashboards — a **Customer Dashboard** and a **Transaction Dashboard** — designed to help stakeholders monitor revenue performance, customer segmentation, and spending patterns.

## 🎯 Objective
To provide business stakeholders with a consolidated view of:
- Customer demographics and credit behavior
- Revenue trends and week-over-week growth
- Transaction patterns across categories, channels, and time periods
- Key segments driving profitability and risk

## 🗂️ Data Model
The report is built on a **two-table data model**:

| Table | Description |
|---|---|
| `cc_detail` | Transaction-level data — includes card category, transaction amount, transaction type, and time-based fields |
| `cust_detail` | Customer-level data — includes demographics, income group, education level, credit limit, and customer segment |

The two tables are connected via a common `Client_Num` key, enabling cross-filtering between the Customer and Transaction dashboards.

## 📈 Dashboards

### 1. Customer Dashboard
- Customer segmentation by income group, education, and card category
- Credit limit distribution and utilization analysis
- Demographic breakdown (age, gender, marital status)
- Customer acquisition trends over time

### 2. Transaction Dashboard
- Revenue trends by week/month
- Transaction volume and value by category (e.g., grocery, fuel, entertainment)
- Channel-wise spending analysis (swipe, chip, online)
- Week-over-week (WoW) revenue growth tracking

## 🧮 Key DAX Measures

| Measure | Purpose |
|---|---|
| `Total Revenue` | Aggregates transaction value across the dataset |
| `WoW Revenue Growth %` | Compares current week revenue to prior week using `CALCULATE` and time intelligence |
| `Revenue (All Customers)` | Uses `CALCULATE` with `ALL()` to remove filter context and show unfiltered totals for comparison |
| `Customer Segment` | Built using `SWITCH(TRUE())` logic to dynamically bucket customers based on income/spend thresholds |

🛠️ Tools Used
- **Power BI Desktop** — data modeling, DAX measures, dashboard design
- **Power Query** — data cleaning and transformation
- **DAX (Data Analysis Expressions)** — calculated measures and KPIs

🔑 Key Insights
- Identified top revenue-generating customer segments by income group and card category
- Highlighted week-over-week revenue fluctuations to flag seasonal or promotional impact
- Surfaced high-value customer segments for targeted retention strategies

🚀 How to Use
1. Open `Credit_Card_Financial_Analysis.pbix` in Power BI Desktop
2. Use slicers on each dashboard to filter by time period, card category, or customer segment
3. Toggle between the Customer and Transaction dashboard tabs to explore linked insights

📌 Future Enhancements
- Add predictive churn scoring using customer transaction patterns
- Incorporate a risk/default indicator segment
- Build a mobile-optimized report layout

---
*This project was developed as part of a portfolio to demonstrate data modeling, DAX proficiency, and dashboard design skills for Business/Data Analyst roles.*
