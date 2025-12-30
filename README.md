# Bank-Fraud-And-Transaction-Analysis
End-to-end bank transaction and fraud analysis using SQL Server (SSMS) and Power BI, focusing on fraud rate, high-risk merchants, and actionable insights.
This project focuses on analyzing bank transactions and fraud patterns using SQL Server Management Studio (SSMS) and visualizing insights through Power BI dashboards.
The goal of this project is to understand transaction behavior, measure fraud risk, and identify high-risk merchants to support fraud reduction strategies.

 Tools & Technologies Used

SQL Server Management Studio (SSMS)

Power BI

SQL (Joins, Subqueries, CTEs, Window Functions)

Data Modeling & Visualization

 Dataset Description

The analysis is based on four relational tables:

Customers – customer-level information

Transactions – transaction details and amounts

Merchants – merchant details and categories

Fraud Flags – fraud indicators and risk scores

These tables were joined using INNER JOIN, LEFT JOIN, and appropriate keys to ensure accurate analysis.

 SQL Analysis & Techniques

The following SQL concepts were extensively used:

Multiple table joins to combine transactional, customer, merchant, and fraud data

Subqueries & CTEs (Common Table Expressions) for step-by-step logical analysis

Window functions such as NTILE, RANK, and aggregations

Fraud rate calculations

Risk-based merchant ranking

Key SQL Insights:

Overall fraud rate across transactions

Fraud rate by merchant category

Identification of top 5% high-risk merchants contributing the most fraud loss

Estimation of potential fraud reduction by monitoring or blocking risky merchants

 Power BI Dashboard

The SQL insights were visualized using Power BI, focusing on clarity and business usability.

Dashboard Features:

KPI Cards – Total Transactions, Fraud Transactions, Fraud Rate

Stacked Column Charts – Fraud vs Non-Fraud analysis

Bar Charts – Merchant-wise fraud exposure

Donut & Pie Charts – Fraud distribution by category

Map Chart – Geographic transaction patterns

The dashboards are designed to be clean, interactive, and business-friendly, enabling quick decision-making.

 Key Business Insights

A small percentage of merchants contribute to a large portion of fraud losses

Targeting the top risky merchants can significantly reduce overall fraud exposure

Fraud patterns vary across merchant categories and locations

Risk-based monitoring is more effective than blanket controls

 Outcome

This project demonstrates:

Strong SQL analytical skills

Ability to translate raw data into actionable business insights
<img width="867" height="496" alt="BANK FRAUD AND ANALYSIS 1" src="https://github.com/user-attachments/assets/a0b63a27-aaef-4de3-a45d-ed711523f635" />


Effective use of Power BI for storytelling

Understanding of fraud analytics and risk mitigation strategies
