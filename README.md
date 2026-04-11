📌 Project Overview

Project Title: Retail Sales Analysis
Level: Beginner to Intermediate
Database: p1_retail_db
Tools Used: SQL, PostgreSQL

This project demonstrates practical SQL skills commonly used by Data Analysts for data cleaning, exploratory data analysis (EDA), and business insight generation.

The main objective of this project is to analyze retail sales data and answer real-world business questions using SQL queries.

🎯 Objectives
Create and set up a retail sales database
Clean the dataset by identifying and removing null values
Perform exploratory data analysis
Answer business-related questions using SQL
Generate actionable insights from sales data
🗂️ Database Setup
Create Database
CREATE DATABASE p1_retail_db;
Create Table
CREATE TABLE retail_sales (
    transactions_id INT PRIMARY KEY,
    sale_date DATE,
    sale_time TIME,
    customer_id INT,
    gender VARCHAR(10),
    age INT,
    category VARCHAR(35),
    quantity INT,
    price_per_unit FLOAT,
    cogs FLOAT,
    total_sale FLOAT
);
🧹 Data Cleaning
Check Total Records
SELECT COUNT(*) FROM retail_sales;
Unique Customers
SELECT COUNT(DISTINCT customer_id) FROM retail_sales;
Unique Categories
SELECT DISTINCT category FROM retail_sales;
Check Null Values
SELECT *
FROM retail_sales
WHERE sale_date IS NULL
   OR sale_time IS NULL
   OR customer_id IS NULL
   OR gender IS NULL
   OR age IS NULL
   OR category IS NULL
   OR quantity IS NULL
   OR price_per_unit IS NULL
   OR cogs IS NULL;
Delete Null Values
DELETE FROM retail_sales
WHERE sale_date IS NULL
   OR sale_time IS NULL
   OR customer_id IS NULL
   OR gender IS NULL
   OR age IS NULL
   OR category IS NULL
   OR quantity IS NULL
   OR price_per_unit IS NULL
   OR cogs IS NULL;
📈 Business Analysis Queries
1. Sales on Specific Date
SELECT *
FROM retail_sales
WHERE sale_date = '2022-11-05';
2. Clothing Sales in Nov 2022
SELECT *
FROM retail_sales
WHERE category = 'Clothing'
  AND quantity >= 4
  AND TO_CHAR(sale_date, 'YYYY-MM') = '2022-11';
3. Total Sales by Category
SELECT
    category,
    SUM(total_sale) AS total_sales,
    COUNT(*) AS total_orders
FROM retail_sales
GROUP BY category;
4. Average Age of Beauty Customers
SELECT
    AVG(age) AS average_customer_age
FROM retail_sales
WHERE category = 'Beauty';
5. High Value Transactions
SELECT *
FROM retail_sales
WHERE total_sale >= 1000;
6. Transactions by Gender and Category
SELECT
    gender,
    category,
    COUNT(transactions_id) AS total_transactions
FROM retail_sales
GROUP BY gender, category;
7. Best Selling Month in Each Year
SELECT *
FROM (
    SELECT
        EXTRACT(YEAR FROM sale_date) AS year,
        EXTRACT(MONTH FROM sale_date) AS month,
        AVG(total_sale) AS avg_sales,
        RANK() OVER (
            PARTITION BY EXTRACT(YEAR FROM sale_date)
            ORDER BY AVG(total_sale) DESC
        ) AS rank
    FROM retail_sales
    GROUP BY 1, 2
) AS ranked_sales
WHERE rank = 1;
8. Top 5 Customers
SELECT
    customer_id,
    SUM(total_sale) AS total_sales
FROM retail_sales
GROUP BY customer_id
ORDER BY total_sales DESC
LIMIT 5;
9. Unique Customers by Category
SELECT
    category,
    COUNT(DISTINCT customer_id) AS unique_customers
FROM retail_sales
GROUP BY category;
10. Sales Shift Analysis
WITH hourly_sales AS (
    SELECT *,
        CASE
            WHEN EXTRACT(HOUR FROM sale_time) < 12 THEN 'Morning'
            WHEN EXTRACT(HOUR FROM sale_time) BETWEEN 12 AND 17 THEN 'Afternoon'
            ELSE 'Evening'
        END AS shift
    FROM retail_sales
)
SELECT
    shift,
    COUNT(*) AS total_orders
FROM hourly_sales
GROUP BY shift;
📌 Key Findings
Sales are distributed across multiple product categories
High-value transactions above ₹1000 are present
Monthly sales trends reveal peak selling periods
Top customers contribute significantly to revenue
Shift analysis helps understand customer buying behavior
✅ Conclusion

This project provides a strong foundation in SQL for aspiring Data Analysts.
It covers:

Database creation
Data cleaning
EDA
Business analysis
Insight generation

This project is highly suitable for GitHub portfolios, resumes, and interviews.

🚀 How to Use
Clone this repository
Create the database
Run the SQL scripts
Explore business insights
Modify queries for further analysis
⭐ Skills Demonstrated
SQL Queries
Data Cleaning
Aggregation Functions
Window Functions
Common Table Expressions (CTE)
Business Analysis
Data Insights
