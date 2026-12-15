#🛍️ Customer Shopping Behavior Analysis

An end-to-end data analytics project examining customer purchasing patterns, product preferences, demographic trends, and subscription behaviors across 3,900 retail transactions. Using Python, PostgreSQL, and Power BI, this project transforms raw transactional data into actionable business recommendations.

📋 Project Overview

Understanding why and how customers shop is critical for driving revenue and retention. This project evaluates 3,900 customer purchases across multiple product categories to uncover spending habits, segment customers by loyalty, evaluate discount effectiveness, and build an interactive business intelligence dashboard.

📊 Dataset Summary

Total Records: 3,900 rows | Features: 18 columns

Customer Demographics: Age, Gender, Location, Subscription Status

Purchase Details: Item Purchased, Category (Clothing, Accessories, Footwear, Outerwear), Purchase Amount (USD), Season, Size, Color

Shopping Behavior: Discount Applied, Promo Code Used, Previous Purchases, Frequency of Purchases, Review Rating, Shipping Type

🛠️ Tech Stack & Tools

Python (pandas, SQLAlchemy): Data cleaning, exploratory data analysis (EDA), feature engineering, and automated database ingestion.

PostgreSQL: Relational database storage and complex SQL querying for business metrics.

Power BI: Interactive dashboard creation for executive reporting and dynamic filtering.

⚙️ End-to-End Workflow

1. Data Cleaning & Feature Engineering (Python)

Missing Value Imputation: Identified 37 null entries in the Review Rating column and imputed them using the median rating grouped by product category.

Standardization & Deduplication: Converted all column headers to snake_case and dropped the redundant promo_code_used column after verifying 100% overlap with discount_applied.

Feature Engineering:

Binned customer ages into distinct demographic tiers (age_group: Young Adult, Middle-aged, Adult, Senior).

Derived purchase_frequency_days from categorical purchase frequency labels.

Database Integration: Loaded the cleaned DataFrame directly into a PostgreSQL database for structured querying.

2. Business Analysis (PostgreSQL)

Executed 10 targeted SQL queries to answer core business questions, uncovering key insights:

Revenue by Gender: Male shoppers generated $157,890 compared to $75,191 from female shoppers.

High-Spending Discount Users: Identified 839 customers who utilized a discount code yet still spent above the overall average purchase amount ($59.76).

Top-Rated Products: Gloves (3.86), Sandals (3.84), and Boots (3.82) achieved the highest average customer review ratings.

Shipping Preferences: Express shipping users had a higher average spend ($60.48) compared to Standard shipping users ($58.46).

Subscription Impact: Non-subscribers account for 73% of the customer base (2,847 customers, $170,436 total revenue) vs. 27% subscribers (1,053 customers, $62,645 total revenue), highlighting strong potential for subscription growth.

Discount Dependency: Hats (50.00%), Sneakers (49.66%), and Coats (49.07%) relied most heavily on promotional discounts.

Customer Segmentation: Segmented the user base into Loyal (3,116), Returning (701), and New (83) customers based on historical purchase counts.

Top Age Group: Young Adults led revenue generation at $62,143, followed closely by Middle-aged shoppers ($59,197).

3. Interactive Dashboard (Power BI)

Designed a cohesive, interactive Customer Behavior Dashboard featuring:

Executive KPI Cards: Total Customers (3.9K), Average Purchase Amount ($59.76), and Average Review Rating (3.75).

Visual Breakdowns: Donut chart for subscription split, bar charts for revenue/sales by product category, and horizontal bar charts tracking revenue/sales across age groups.

Dynamic Slicers: Interactive filtering by Subscription Status, Gender, Category, and Shipping Type.

💡 Strategic Business Recommendations

Boost Subscriptions: Introduce exclusive perks (e.g., early access, member-only discounts) to convert the 73% non-subscriber base—especially the 2,518 repeat buyers who are not yet subscribed.

Strengthen Loyalty Programs: Implement tiered rewards to incentivize New (83) and Returning (701) customers to transition into the Loyal segment.

Optimize Discount Policies: Audit high-discount categories like Hats and Sneakers (~50% discount rate) to protect profit margins while maintaining sales volume.

Targeted Product Positioning: Feature top-rated items (Gloves, Sandals) and category best-sellers (Jewelry, Blouse, Jacket) prominently in seasonal marketing campaigns.

Demographic & Shipping Focus: Tailor ad spend toward Young Adults and offer bundle incentives for Express Shipping users who demonstrate higher average order values.
