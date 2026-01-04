## Problem Statement
McDonald’s wants an interactive way to evaluate sales performance and customer purchasing behavior using transactional order data. Stakeholders need clear insights into total revenue, category performance, top-selling items, order volume patterns, and time-based trends (daily, monthly, weekdays vs weekends, and time-of-day). This project focuses on building a dynamic Excel dashboard that enables easy exploration of these KPIs to support better business decisions.

## Dataset Overview
The dataset consists of two tables:
- Menu Items: Contains the master list of products, including menu item name, category, and price (used to classify items and calculate revenue by category/item).
- Order Details: Transaction-level data containing order identifiers, order date/time, and items purchased per order (used to calculate order counts, item frequency, items per order, and time-based sales trends).

## Solution 
Built a dynamic, multi-section Excel dashboard using Pivot Tables/Charts, slicers, and KPI cards to deliver actionable insights, including:
- Revenue KPIs: Total revenue, revenue by category, and revenue by menu item
- Order Insights: Orders per day, average items per order, and most frequently ordered items
- Time-Based Trends: Monthly revenue comparison, order volume by time-of-day, and weekday vs weekend patterns
- Top Performers: Top 5 menu items by sales/volume for quick comparison
The dashboard supports interactive filtering (e.g., by category, time period, and item) to help stakeholders quickly identify trends, peak demand periods, and high-performing products.
