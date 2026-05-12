# Maven-Market-Dashboard

Maven Market Sales Analytics Dashboard
1. Project Title 

Maven Market: Sales & Profit Performance Dashboard

A dynamic and interactive Power BI dashboard designed to analyze sales, profit, returns, and customer purchasing trends across multiple countries and product brands.

2. Short  Purpose

The Maven Market Dashboard helps business users monitor overall business performance using KPIs, sales trends, profit analysis, return rates, and regional insights.

The dashboard enables decision-makers to identify top-performing brands, analyze revenue trends, compare country-wise sales performance, and track business targets effectively.

3. Tech Stack

The dashboard was built using the following tools and technologies:

Power BI Desktop — Main data visualization platform used for report creation.
Power Query — Used for data cleaning, transformation, and shaping.
DAX (Data Analysis Expressions) — Used for calculated measures, KPIs, and business logic.
Data Modeling — Relationships created between Customers, Products, Stores, Calendar, and Transactions tables.
Excel / CSV Files — Source data files used for analysis.
Bookmarks & Filters — Used for navigation and interactive dashboard experience.
4. Data Source

Source data used in the dashboard:

Maven Market transactional dataset
Customer data
Product data
Regional & store data
Return transactions
Calendar table for time intelligence

Dataset includes sales information from:

USA
Canada
Mexico
5. Data Cleaning & Transformation

Performed using Power Query:

Removed null values
Changed incorrect data types
Created calculated columns
Combined transaction files
Added conditional columns
Created date hierarchy columns
Extracted business-related attributes

Examples:

Full Name
Birth Year
Price Tier
Weekend Indicator
Discount Price
6. Data Modeling

Created a relational data model using:

One-to-many relationships
Star schema structure
Shared lookup tables
Calendar-based time intelligence

Tables connected:

Customers
Products
Stores
Regions
Calendar
Transaction_Data
Return_Data
7. DAX Measures Created

Important DAX measures used in the dashboard:

Measure Name	Purpose
Total Transactions	Counts total sales transactions
Total Revenue	Calculates total revenue
Total Profit	Calculates overall profit
Profit Margin	Profit percentage analysis
Return Rate	Percentage of returned products
Quantity Sold	Total quantity sold
Quantity Returned	Total returned quantity
Weekend Transactions	Transactions during weekends
YTD Revenue	Year-to-date revenue tracking
Revenue Target	Monthly target comparison
Last Month Revenue	Previous month comparison
8. Dashboard Features
KPI Cards
Current Month Transactions
Current Month Profit
Current Month Returns
Interactive Visuals
Treemap by Country
Revenue Trend Analysis
Profit by Country
Revenue vs Target Gauge
Brand-wise Performance Matrix
Filters / Slicers
Country
Product Brand
Price Tier
9. Business Insights

Some key insights identified from the dashboard:

USA generated the highest revenue and profit.
Return rate remained below 1%, indicating strong product satisfaction.
Medium price-tier products contributed the highest revenue share.
Monthly revenue showed consistent growth trends.
Certain product brands delivered significantly higher profit margins.
10. Conclusion

The Maven Market Dashboard provides a complete overview of business performance and helps stakeholders make data-driven decisions using real-time visual insights.

The project demonstrates skills in:

Data cleaning
Data modeling
DAX calculations
Dashboard design
Business analysis
Power BI storytelling
