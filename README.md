# 📊 Retail Sales Analysis using SQL

A beginner-friendly **SQL Data Analysis Project** focused on **data cleaning, exploratory data analysis (EDA), and business insights generation** using retail sales data.

---

## 📌 Project Overview

This project demonstrates practical SQL skills commonly used by **Data Analysts**.

It includes:

- Database creation
- Table creation
- Data cleaning
- Exploratory data analysis
- Business query solving
- Customer insights
- Sales trend analysis

---

## 🎯 Objectives

- Create retail sales database
- Clean missing and null values
- Analyze customer purchasing behavior
- Find sales trends
- Generate business insights using SQL

---

## 🗂️ Database Setup

### Create Database

```sql
CREATE TABLE RETAIL_SALES (
    TRANSACTIONS_ID INT PRIMARY KEY,
    SALE_DATE DATE,
    SALE_TIME TIME,
    CUSTOMER_ID INT,
    GENDER VARCHAR(10),
    AGE INT,
    CATEGORY VARCHAR(35),
    QUANTITY INT,
    PRICE_PER_UNIT FLOAT,
    COGS FLOAT,
    TOTAL_SALE FLOAT
);
```
---

## 🧹 Data Cleaning Queries

### Total Records

```sql
SELECT COUNT(*) FROM RETAIL_SALES;
```
---

### Unique Customers

```sql
SELECT COUNT(DISTINCT CUSTOMER_ID)
FROM RETAIL_SALES;
```

---

### Unique Categories

```sql
SELECT DISTINCT CATEGORY
FROM RETAIL_SALES;
```

---

### Check Null Values

```sql
SELECT *
FROM RETAIL_SALES
WHERE SALE_DATE IS NULL
   OR SALE_TIME IS NULL
   OR CUSTOMER_ID IS NULL
   OR GENDER IS NULL
   OR AGE IS NULL
   OR CATEGORY IS NULL
   OR QUANTITY IS NULL
   OR PRICE_PER_UNIT IS NULL
   OR COGS IS NULL
   OR TOTAL_SALE IS NULL;
```

---

### Delete Null Values

```sql
DELETE FROM RETAIL_SALES
WHERE SALE_DATE IS NULL
   OR SALE_TIME IS NULL
   OR CUSTOMER_ID IS NULL
   OR GENDER IS NULL
   OR AGE IS NULL
   OR CATEGORY IS NULL
   OR QUANTITY IS NULL
   OR PRICE_PER_UNIT IS NULL
   OR COGS IS NULL
   OR TOTAL_SALE IS NULL;
```

---

## 📊 Retail Sales Analysis Queries

---

### 1️⃣ Sales on Specific Date 

```sql
SELECT *
FROM RETAIL_SALES
WHERE SALE_DATE = '2022-11-05';
```

---

### 2️⃣ Clothing Sales in Nov 2022

```sql
SELECT *
FROM RETAIL_SALES
WHERE CATEGORY = 'CLOTHING'
  AND QUANTITY >= 4
  AND TO_CHAR(SALE_DATE, 'YYYY-MM') = '2022-11';
```

---

### 3️⃣ Total Sales by Category

```sql
SELECT
    CATEGORY,
    SUM(TOTAL_SALE) AS TOTAL_SALES,
    COUNT(*) AS TOTAL_ORDERS
FROM RETAIL_SALES
GROUP BY CATEGORY;
```

---

### 4️⃣ Average Age of Beauty Customers

```sql
SELECT
    AVG(AGE) AS AVERAGE_CUSTOMER_AGE
FROM RETAIL_SALES
WHERE CATEGORY = 'BEAUTY';
```

---

### 5️⃣ High Value Transactions

```sql
SELECT *
FROM RETAIL_SALES
WHERE TOTAL_SALE >= 1000;
```

---

### 6️⃣ Transactions by Gender and Category

```sql
SELECT
    GENDER,
    CATEGORY,
    COUNT(TRANSACTIONS_ID) AS TOTAL_TRANSACTIONS
FROM RETAIL_SALES
GROUP BY GENDER, CATEGORY;
```

---

### 7️⃣ Best Selling Month in Each Year

```sql
SELECT *
FROM (
    SELECT
        EXTRACT(YEAR FROM SALE_DATE) AS YEAR,
        EXTRACT(MONTH FROM SALE_DATE) AS MONTH,
        AVG(TOTAL_SALE) AS AVG_SALES,
        RANK() OVER (
            PARTITION BY EXTRACT(YEAR FROM SALE_DATE)
            ORDER BY AVG(TOTAL_SALE) DESC
        ) AS RANK
    FROM RETAIL_SALES
    GROUP BY 1,2
) AS T1
WHERE RANK = 1;
```

---

### 8️⃣ Top 5 Customers

```sql
SELECT
    CUSTOMER_ID,
    SUM(TOTAL_SALE) AS TOTAL_SALES
FROM RETAIL_SALES
GROUP BY CUSTOMER_ID
ORDER BY TOTAL_SALES DESC
LIMIT 5;
```

---

### 9️⃣ Unique Customers by Category

```sql
SELECT
    CATEGORY,
    COUNT(DISTINCT CUSTOMER_ID) AS UNIQUE_CUSTOMERS
FROM RETAIL_SALES
GROUP BY CATEGORY;
```

---

### 🔟 Shift Wise Sales Analysis

```sql
WITH HOURLY_SALES AS (
    SELECT *,
        CASE
            WHEN EXTRACT(HOUR FROM SALE_TIME) < 12 THEN 'MORNING'
            WHEN EXTRACT(HOUR FROM SALE_TIME) BETWEEN 12 AND 17 THEN 'AFTERNOON'
            ELSE 'EVENING'
        END AS SHIFT
    FROM RETAIL_SALES
)
SELECT
    SHIFT,
    COUNT(*) AS TOTAL_ORDERS
FROM HOURLY_SALES
GROUP BY SHIFT;
```

---

## 📌 Key Findings

- Clothing and Beauty categories **show strong sales**
- Peak sales months identified
- Top customers contribute **high revenue**
- Evening shift shows strong transaction volume
- High-value transactions available

---

## 🚀 Skills Used
- SQL
- PostgreSQL
- Data Cleaning
- EDA
- Window Functions
- CTE
- Business Analysis
- Customer Analytics

---

A beginner-friendly SQL project focused on retail sales data analysis, data cleaning, and business insights.

## 💼 Author

**Ganesh**  
Aspiring Data Analyst | SQL | Excel | Power BI | Python | AWS | Machine Learning

---









