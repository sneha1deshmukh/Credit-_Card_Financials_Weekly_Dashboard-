📊 Credit Card Financials Weekly Dashboard

A complete end-to-end BI project using SQL + Power BI

Overview

This project analyzes credit-card transactions and customer financial behavior using SQL for data preparation and Power BI for dashboard design.
It includes two dashboards:

Credit Card Transaction Report

Credit Card Customer Report

Together, they provide insights into revenue trends, customer segments, card categories, expenditure patterns, and weekly performance metrics.

🔧 Tools & Technologies

SQL – Data cleaning, transformation, and aggregation

Power BI – Dashboard design, visuals, slicers, KPIs

Excel/CSV – Data source

DAX – Calculations for KPIs and time-series metrics

🗂️ Project Structure
/data 
   └── credit_card_transactions.csv
   └── customers.csv

/sql
   └── ccdb.sql  (schema + transformations)

/dashboard
   └── Credit_Card_Report.pbix

/reports
   └── Credit card transaction report.pdf
   └── Credit card customer report.pdf

README.md

📌 Key Performance Indicators (KPIs)
Transaction Report KPIs

Total Revenue: 57M

Total Transaction Amount: 46M

Total Transaction Count: 667K

Total Interest Earned: 8M

Customer Report KPIs

Total Revenue: 57M

Total Income: 588M

Customer Satisfaction Score (CSS): 10K

Total Interest Earned: 8M

📈 Dashboard Insights
1. Transaction Dashboard
Major Charts

Revenue by Expenditure Type: Bills, Entertainment, Fuel, Grocery, Food, Travel

Revenue by Education Level: Graduate, High School, Unknown, Uneducated, Post-Graduate, Doctorate

Revenue by Customer Job: Businessman, White-Collar, Govt, Retirees, Self-employed, Blue-Collar

Revenue by Card Category: Blue, Silver, Gold, Platinum

Revenue by Use Type: Swipe, Chip, Online

Quarterly Revenue & Transaction Cost Trend: Q1–Q4

Slicers: Week Start Date, Income Level, Gender, Quarters, Card Category

2. Customer Dashboard
Major Charts

Revenue by Week (Time Series)

Revenue by Age Group: 20–30, 30–40, 40–50, 50–60, 60+

Revenue by Marital Status: Married, Single, Unknown

Revenue by Education Level

Revenue by Top 5 States: TX, NY, CA, FL, NJ

Revenue by Income Group: High, Medium, Low

Slicers: Week Start Date, Gender, Quarter, Card Category

🔍 What This Project Demonstrates

Ability to clean and prepare raw financial data using SQL

Designing multi-page dynamic dashboards in Power BI

Creating KPIs, DAX measures, and drill-down insights

Understanding customer segmentation and financial behavior

Translating business questions into data-driven visuals

🚀 Key Business Insights (Examples)

These are insights that make your project look analytical, not just “visual.”

Bills and entertainment are the highest revenue-generating categories.

Graduate customers contribute the largest share of revenue across education levels.

Blue card holders drive majority of revenue compared to Silver/Gold/Platinum.

Swipe transactions generate more revenue than chip or online payments.

Age group 40–50 contributes the highest customer revenue.

Businessmen generate significantly higher income and revenue compared to other job segments.

📂 How i Use This Project

Download the .pbix file from /dashboard

Load the CSV files into Power BI

Review SQL transformations in /sql/ccdb.sql

Refresh the data to reproduce the dashboards
