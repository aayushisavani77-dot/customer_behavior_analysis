# customer_behavior_analysis
An end-to-end data analytics project analyzing customer purchasing patterns, product preferences, and subscription trends using Python, PostgreSQL, Power BI, and Gamma.

📌 Project Overview

The goal of this project is to uncover actionable business insights from customer shopping data across different demographics, product categories, and shipping preferences. By cleaning raw transactional data, querying key business metrics in SQL, building an interactive Power BI dashboard, and presenting findings via a Gamma presentation, this project provides data-driven recommendations to improve customer retention and revenue.

🛠️ Tools & Technologies Used

• Python (Pandas, SQLAlchemy): Data cleaning, handling missing values, standardizing column names, and feature engineering (age_group, purchase_frequency_days).
• PostgreSQL (pgAdmin 4): Database management, data storage, and writing analytical SQL queries (CTEs, Window Functions, Aggregations).
• Power BI: Interactive dashboard design, KPI cards, custom color theming, and dynamic slicers.
• Gamma AI: Executive summary presentation (PPT) highlighting key business insights and strategic recommendations.

🔄 Project Workflow


1. Data Cleaning & Feature Engineering (Python)

• Standardized all column names to snake_case (e.g., Purchase Amount (USD) → purchase_amount).
• Handled missing values and verified data types across 3,900 customer records.
• Engineered new analytical features:
	• age_group: Categorized customers into 4 quartiles (Young Adult, Adult, Middle-aged, Senior).
	• purchase_frequency_days: Mapped text-based purchase frequencies (Weekly, Monthly, Quarterly, Annually) into numerical day intervals (7, 30, 90, 365).

2. Data Analysis & Querying (PostgreSQL)

Loaded the cleaned dataset into a PostgreSQL database (customer_behavior) and executed SQL queries to answer key business questions:
• Total revenue and average spend segmented by Subscription Status.
• Top 3 best-selling products within each Category using ROW_NUMBER() and CTEs.
• Customer distribution across age groups, shipping types, and discount usage.

3. Data Visualization (Power BI)

Designed a clean, monochromatic purple-themed Customer Behaviour Dashboard featuring:
• KPI Cards: Total Customers (3.9K), Average Purchase Amount ($59.76), and Average Review Rating (3.75).
• Visuals:
	• % of Customer by Subscription Status (Donut Chart)
	• Revenue by Category & Sales by Category (Column Charts)
	• Revenue by Age Group & Sales by Age Group (Bar Charts)
• Interactive Slicers: Filter dynamically by Subscription Status, Gender, Category, and Shipping Type.

4. Executive Presentation (Gamma)

• Created a structured, visual presentation using Gamma to summarize the methodology, dashboard visuals, key findings, and actionable recommendations for stakeholders.

📊 Key Insights

• Subscription Gap: Only 27% of customers are subscribed, while 73% are non-subscribers—presenting a major growth opportunity for loyalty programs.
• Top Performing Category: Clothing leads both in total revenue ($100K+) and total sales volume, followed by Accessories, Footwear, and Outerwear.
• Core Demographic: Young Adults generate the highest revenue and order volume among all age groups.
• Customer Satisfaction: Overall product satisfaction remains solid with an average review rating of 3.75 / 5.0.

💡 Business Recommendations

1. Boost Subscriptions: Offer exclusive discounts or free express shipping incentives to convert the 73% non-subscribed customer base into repeat subscribers.
2. Targeted Marketing for Young Adults: Focus ad spend and seasonal campaigns on the Young Adult and Middle-aged segments, as they drive the majority of revenue.
3. Cross-Selling Strategy: Bundle high-performing Clothing items with Accessories and Footwear to increase the average order value above $59.76.
