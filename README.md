# Customer Shopping Behavior Analysis

An end-to-end data analytics project using **Python, Microsoft SQL Server, and Power BI** to explore customer purchasing patterns, product categories, spending, discounts, subscriptions, and Customer loyalty.

## Business Problem

A retail company wants to understand customer shopping behavior to improve sales, customer satisfaction, and long-term loyalty. This project explores how demographic attributes, product categories, discounts, reviews, shipping, payment preferences, and repeat-purchase behavior relate to shopping activity.

## Project Objectives

- Clean and prepare the customer shopping dataset with Python.
- Engineer useful analytical features such as age groups and purchase-frequency days.
- Use SQL Server to answer business questions about revenue, products, discounts, subscriptions, and loyalty.
- Build an interactive Power BI dashboard for exploring customer and sales patterns.

## Tools & Technologies

- **Python:** pandas, SQLAlchemy, Pyodbc
- **Database:** Microsoft SQL Server
- **Visualization:** Microsoft Power BI
- **Notebook:** Jupyter Notebook

## Dataset

The supplied CSV contains **3,900 rows** and **18 original columns**, including customer age and gender, purchased item, category, purchase amount, location, season, review rating, subscription status, shipping type, discount, previous purchases, payment method, and purchase frequency.

## Workflow

### 1. Python – Data Preparation

The notebook:
- Loads and inspects the CSV with pandas.
- Identifies 37 missing values in `Review Rating`.
- Imputes missing ratings using the median rating within each product category.
- Standardizes column names to lowercase snake_case.
- Creates a quartile-based `age_group` feature.
- Maps purchase-frequency labels to approximate day values in `purchase_frequency_days`.
- Removes `promo_code_used` after checking that it matches `discount_applied` for all records.
- Connects to SQL Server using SQLAlchemy and pyodbc and loads the prepared data into the `customer` table.

### 2. SQL Server – Business Analysis

`Customer_Behavior.sql` contains queries covering:
1. Revenue by gender.
2. Discount users whose purchase amount is at least the overall average.
3. Top five products by average review rating.
4. Average purchase amount for Standard and Express shipping.
5. Customer count, average spend, and revenue by subscription status.
6. Products with the highest discount-use percentages.
7. New, Returning, and Loyal customer segments.
8. Top three purchased products in each category.
9. Subscription status among repeat buyers.
10. Revenue contribution by age group.

### 3. Power BI – Dashboard

The dashboard includes:
- KPI cards: average purchase amount, average review rating, and customer count.
- Slicers: subscription status, gender, category, and shipping type.
- Charts: subscription share, revenue by category, sales by category, revenue by age group, and sales by age group.

![Customer Behavior Dashboard](Customer_Behavior_Dashboard.png)

## Selected Findings

- Total recorded purchase amount: **$233,081**.
- Average purchase amount: **$59.76**.
- Average review rating in the original CSV: **3.75/5** (before imputation).
- Highest-revenue category: **Clothing**, with **$104,264** recorded revenue.
- Female customer revenue: **$75,191**; male customer revenue: **$157,890**.
- Average purchase amount: subscribers **$59.49**; non-subscribers **$59.87**.

These are descriptive results from the supplied dataset and should not be interpreted as causal relationships.

## Repository Structure

```text
Customer-Shopping-Behavior/
├── Customer_Shopping_Behavior.ipynb
├── Customer_Behavior.sql
├── customer_shopping_behavior.csv
├── Customer_Behavior_Dashboard.pbix
├── Customer_Behavior_Dashboard.png
├── Customer_Shopping_Behavior_Project_Report.docx
├── Customer_Shopping_Behavior_Project_Presentation.pptx
└── README.md
```

## How to Run

### Python notebook
1. Install Python and Jupyter.
2. Install dependencies:
   ```bash
   pip install pandas sqlalchemy pyodbc
   ```
3. Keep the notebook and CSV in the same folder.
4. Open `Customer_Shopping_Behavior.ipynb` and run the cells in order.

### SQL Server
1. Install and start SQL Server (the notebook was configured for a local SQL Server Express instance).
2. Create a database named `Customer_Behavior`, or update the notebook connection settings.
3. Ensure the appropriate Microsoft ODBC Driver for SQL Server is installed.
4. Update the server, database, and driver values in the notebook for your environment.
5. Run the notebook's SQL-loading cell to create/replace the `customer` table.
6. Open `Customer_Behavior.sql` in SQL Server Management Studio and execute the queries.

### Power BI
Open `Customer_Behavior_Dashboard.pbix` in Power BI Desktop. If prompted, update the data source connection to your local dataset or SQL Server.

## Notes & Limitations

- The supplied CSV does not contain a transaction date, so time-series trends cannot be established from this file.
- The project brief mentions online versus offline channels, but there is no dedicated channel column in the supplied dataset.
- Purchase-frequency-to-days values are approximate mappings based on the category labels.
- SQL Server connection details are local-machine-specific and must be updated by another user.
- Findings are descriptive and do not establish causation.

## Deliverables

- Python notebook for preparation and feature engineering.
- SQL script with ten business-analysis queries.
- Power BI dashboard (`.pbix`) and screenshot.
- Project report and presentation.
