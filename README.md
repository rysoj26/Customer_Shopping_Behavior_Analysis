# Customer_Shopping_Behavior_Analysis

# Customer Shopping Behavior Analysis

An end-to-end data analysis project focused on understanding customer purchasing behavior, product performance, subscription patterns, and sales trends using **Python, PostgreSQL, SQL, and Power BI**.

## Dashboard Preview

![Customer Behavior Dashboard](images/Customer_Behavior_dashboard.PNG)

The interactive Power BI dashboard provides an overview of customer behavior through key performance indicators, category analysis, age-group analysis, subscription status, and interactive filters.

## Project Overview

This project analyzes **3,900 customer records** containing information about customer demographics, products, purchases, reviews, subscriptions, shipping, discounts, payment methods, and purchase frequency.

The project follows this workflow:

**Data Collection → Data Cleaning → Feature Engineering → SQL Analysis → Data Visualization → Business Insights**

## Data Preparation

Using **Python and Pandas**, the dataset was prepared for analysis by:

- Inspecting the dataset structure and data types
- Performing exploratory data analysis
- Handling missing review ratings
- Standardizing column names
- Creating customer age groups
- Converting purchase frequency into days
- Checking relationships between discount and promotional-code fields
- Preparing the cleaned dataset for database analysis

## SQL Analysis

The cleaned data was loaded into **PostgreSQL** for further analysis.

Key business questions explored include:

- What is the revenue by gender and subscription status?
- Do subscribers spend more than non-subscribers?
- Which products have the highest average review ratings?
- Which products have the highest discount rates?
- How do customers differ by purchasing behavior?
- What are the top products within each category?
- Are repeat customers more likely to subscribe?
- How does revenue vary across age groups?
- How does average spending differ by shipping type?

SQL techniques used include **aggregation, filtering, CASE statements, subqueries, CTEs, and window functions**.

## Power BI Dashboard

The final Power BI dashboard presents the analysis through interactive visuals and filters.

### Key Performance Indicators

- **3.9K** — Number of Customers
- **$59.76** — Average Purchase Amount
- **3.75** — Average Review Rating

### Dashboard Visualizations

- Customer subscription distribution
- Revenue by category
- Sales by category
- Revenue by age group
- Sales by age group

### Interactive Filters

- Subscription Status
- Gender
- Category
- Shipping Type

## Tools & Technologies

- **Python** — Data Cleaning & Analysis
- **Pandas** — Data Manipulation
- **Jupyter Notebook** — Analysis Environment
- **PostgreSQL** — Database Management
- **SQL** — Data Analysis & Business Queries
- **SQLAlchemy** — Database Connection
- **Power BI** — Data Visualization & Dashboard Development

## Project Structure

```text
customer-shopping-behavior/
│
├── images/
│   └── Customer_Behavior_dashboard.PNG
│
├── Customer_Shopping_Behavior_Analysis.ipynb
├── customer_behavior_sql_queries.sql
├── customer_shopping_behavior.csv
├── customer_behavior_dashboard.pbix
└── README.md
