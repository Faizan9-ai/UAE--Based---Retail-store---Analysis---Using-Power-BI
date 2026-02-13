#                                        UAE Retail Profit Leak & Margin Intelligence Dashboard (Power BI)
📌 Project Overview

This project is an end-to-end Power BI analytics solution designed to help retail stakeholders identify profit leakage, monitor return behavior, and analyze the impact of discounting on profitability across UAE branches and product categories.

The dashboard is structured into 3 executive-level report pages:

Overview Dashboard – Sales, Profit, Margin, Orders, Returns, Loss Orders

Profit Return Leak Analysis – Return rate trends, return reasons, branch-wise return performance

Discount & Profit Leak Root Cause – Discount impact on profit, category discount contribution, loss orders by discount bucket

🎯 Business Problem

Retail businesses often lose revenue due to:

High return rates and repeated return reasons

Loss-making sub-categories affecting overall margin

Aggressive discounting that increases sales but reduces profit

Branch-level inefficiencies (returns, loss orders, weak profit contribution)

This dashboard helps stakeholders answer where profit is leaking and why.


## Data Storage & Modeling (PostgreSQL)

This project uses PostgreSQL as the backend analytics database. The raw retail CSV files were loaded into PostgreSQL and modeled into a clean star-schema style structure:

fact_orders (100K rows)

fact_returns

dim_products

dim_customers

Power BI connects directly to PostgreSQL for reporting and data refresh, enabling scalable querying and real-world BI workflow simulation.

 ### Key Stakeholder Questions Answered
 
 
## Page 1: Overview (Profit & Margin Intelligence)

1. What is the total sales and total profit for the selected period?

2. What is the overall profit margin %?

3. How many total orders were placed?

4. How many returned orders occurred and what is the return rate %?

5. How many loss orders exist?

6. Which sub-categories contribute most profit (Top 10)?

7. Which sub-categories are loss-making and creating profit leakage?

8. Which branches contribute the highest profit?


 
 ## Page 2: Profit Return Leak Analysis

1. How is the return rate trending month over month?

2. What are the top return reasons driving returns?

3. Which branches have the highest return rate %?

4. Which sub-categories are responsible for the highest loss orders?

5 What is the distribution of return reasons (percentage contribution)?


 
 
 ## Page 3: Discount & Profit Leak Root Cause

1. How do sales and discount % trend over time?

2. Which categories contribute the highest discount amount?

3. What is the relationship between Avg Discount % vs Total Profit by sub-category?

4. Which discount bucket (0–5%, 5–10%, 10–15%, 15–20%, 20%+) creates the highest loss orders?

5. How do sales and profit margin behave across discount buckets?

6. Which discount range looks optimal for sales while maintaining profitability?



📊 KPIs Included

1. Total Sales (AED)

2. Total Profit (AED)
 
3.Profit Margin %

4.Total Orders

5.Returned Orders

6.Return Rate %

7.Loss Orders

8.Avg Discount %

9.Total Discount Amount (AED)




## Dashboard Pages


1) Overview Dashboard

Focus: High-level retail performance + profit leakage signals
Key Visuals:

KPI Cards (Sales, Profit, Margin, Orders, Returns, Return Rate, Loss Orders)

Sales & Profit Trend (Monthly)

Top 10 Profit Sub-categories

Loss-making Sub-categories

Branch-wise Profit Contribution



2) Profit Return Leak Analysis

Focus: Returns, loss orders, and operational leakage
Key Visuals:

Return Rate Trend (Monthly)

Top Return Reasons (Bar)

Return Rate by Branch (Column)

Loss Orders by Sub-category

Return Reason Distribution (Donut)




3) Discount & Profit Leak Root Cause

Focus: Discount-driven profit loss and root causes
Key Visuals:

Sales vs Avg Discount % Trend

Top Categories by Discount Amount

Profit vs Discount % by Sub-category (Scatter)

Loss Orders by Discount Bucket

Sales & Profit Margin by Discount Bucket (Combo)




## 🛠 Tools & Technologies

Power BI Desktop

DAX Measures

Data Modeling (Star Schema)

Power Query (Data Cleaning + Transformation)

Interactive Slicers (MonthYear, Branch)





## 🔥 Key Features

Fully interactive dashboards with slicers

Top-N filtering for profit and loss insights

Root cause breakdown for:

Returns

Loss orders

Discount impact

Branch-level performance comparison





## Business Impact (What this dashboard enables)

This dashboard enables stakeholders to:

1.Detect loss-making product segments

2.Reduce return-driven profit leakage

3.Identify branches with operational issues

4.Optimize discount strategies for profitability

5.Improve margin decision-making using data

6.Profit leakage identification through loss-making segments
