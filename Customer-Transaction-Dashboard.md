# **# Project Overview**

In today’s data-driven market, organizations need deeper insights into customer behavior to improve retention, compliance, and decision-making. This project analyzes customer transactions using SQL and visualizes insights through Power BI dashboards.

## The goal is to answer critical business questions such as:

1. How are customers spending across different segments?

1. What is the monthly revenue trend?

1. Who are the top 5 customers by spend?

1. What are the transaction volumes by city?

1. What is the Year-over-Year (YoY) growth in revenue?

1. How can we calculate customer retention and churn risk?


# **Data Sources**

The project is built on SQL Server and includes the following tables:

* **Customers** →Customer details (ID, name, age, city, income group)

* **Merchants**→ Merchant details (ID, name, category, city)

* **Transactions** → Transaction data (ID, customer, merchant, date, amount, payment method)

* **Calendar** →Custom Date table (created using DAX for time intelligence)

# **Skills & Tools Used**

**SQL →** Data modeling, joins, aggregations, and advanced queries

**Power BI →**Data modeling, DAX measures, and interactive dashboards

**DAX →**

* _**YoY Growth:**_ YoY Revenue = DIVIDE([Total Revenue] - [Last Year Revenue], [Last Year Revenue])

* _**Cumulative Sales:**_ Cumulative Sales = CALCULATE([Total Revenue], FILTER(ALL(Calendar), Calendar[Date] <= MAX(Calendar[Date])))

* _**Retention Rate:**_ (CurrentMonthActive - ChurnedCustomers) / LastMonthActive

_**Income Group Classification using SWITCH**_

# **Key Insights & Dashboards**

* **The dashboard includes multiple visuals:**

* **KPIs (Cards)** → Total Customers, Total Revenue, YoY Growth %, Retention Rate

* **Trends** → Monthly Revenue, Transaction Volume by City, Cumulative Sales

* **Customer Insights **→ Top 5 Customers by Spend, Spend Breakdown by Segment

* **Compliance View** → RLS (Row-Level Security) implemented to restrict access by region

# **How to Use**

1. Clone the repository

1. Set up the database using the provided SQL scripts (create_tables.sql + insert_data.sql)

1. Connect Power BI to SQL Server (DirectQuery)

1. Load the Calendar Table using DAX

1. Open the provided .pbix file to explore dashboards

# **Future Enhancements**

1. Predictive churn modeling using Python/ML integration

1. Adding merchant-level profitability analysis

1. Automating daily data refresh from SQLThis provide
