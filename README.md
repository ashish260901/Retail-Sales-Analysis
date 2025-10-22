📊 Retail Sales Analysis — SQL Project Documentation

Welcome to the Retail Sales Analysis project! This SQL-based project is designed to help analyze sales performance, customer behavior, and product trends from a fictional retail store using a well-structured relational dataset.

This project covers:

📁 Database & Table Creation

🧼 Data Cleaning

📈 Data Exploration

🔍 Business Insights & Analytical Queries

-- ✅ Create Retail Sales Analysis Database
CREATE DATABASE Retail_Sales_Analysis;

-- ✅ Switch to Retail Sales Database
USE Retail_Sales_Analysis;

-- ✅ Create Retail Sales Table Structure
CREATE TABLE Retail_Sales_Analysis (
    transactions_id INT PRIMARY KEY,
    sale_date DATE,
    sale_time TIME,
    customer_id INT,
    gender VARCHAR(50),
    age INT,
    category VARCHAR(50),
    quantity INT,
    price_per_unit FLOAT,
    cogs FLOAT,
    total_sale FLOAT
);

-- 📥 DATA INSERTION
-- ✅ Insert Sample Retail Sales Data
INSERT INTO Retail_Sales_Analysis (transactions_id, sale_date, sale_time, customer_id, gender, age, category, quantity, price_per_unit, cogs, total_sale) VALUES
(432, '2022-03-10', '11:31:00', 17, 'Female', NULL, 'Electronics', 2, 500, 190, 1000),
(1367, '2022-04-15', '11:38:00', 16, 'Female', NULL, 'Electronics', 1, 50, 15.5, 50),
(1391, '2022-03-01', '11:29:00', 130, 'Male', NULL, 'Beauty', 2, 25, 9.25, 50),
(1432, '2022-12-25', '06:24:00', 67, 'Female', NULL, 'Electronics', 2, 500, 245, 1000),
(150, '2022-04-13', '08:25:00', 89, 'Female', NULL, 'Electronics', 4, 30, 16.2, 120),
(845, '2022-10-27', '10:12:00', 25, 'Male', NULL, 'Clothing', 1, 500, 145, 500),
(1150, '2022-08-22', '10:04:00', 77, 'Female', NULL, 'Electronics', 4, 30, 10.2, 120),
(1845, '2022-05-24', '07:06:00', 94, 'Male', NULL, 'Clothing', 1, 500, 185, 500),
(797, '2022-09-16', '06:38:00', 116, 'Male', NULL, 'Clothing', 3, 25, 10.75, 75),
(921, '2022-09-28', '09:34:00', 101, 'Male', NULL, 'Electronics', 3, 25, 8, 75),
(679, '2022-08-26', '08:59:00', 64, 'Female', 18, 'Beauty', NULL, NULL, NULL, NULL),
(746, '2022-07-05', '11:33:00', 42, 'Female', 33, 'Clothing', NULL, NULL, NULL, NULL),
(1225, '2022-02-02', '09:51:00', 137, 'Female', 57, 'Beauty', NULL, NULL, NULL, NULL);

-- 🧪 DATA CLEANING
-- ✅ Find Rows with Missing (NULL) Critical Fields
SELECT * FROM Retail_Sales_Analysis 
WHERE 
     transactions_id IS NULL OR 
     sale_date IS NULL OR
     sale_time IS NULL OR 
     customer_id IS NULL OR 
     gender IS NULL OR
     category IS NULL OR
     price_per_unit IS NULL OR
     cogs IS NULL OR
     total_sale IS NULL;

-- ✅ Delete Rows with Missing (NULL) Values in Critical Fields
DELETE FROM Retail_Sales_Analysis 
WHERE 
     transactions_id IS NULL OR 
     sale_date IS NULL OR
     sale_time IS NULL OR 
     customer_id IS NULL OR 
     gender IS NULL OR
     category IS NULL OR
     price_per_unit IS NULL OR
     cogs IS NULL OR
     total_sale IS NULL;

-- 📊 DATA EXPLORATION
-- ✅ Total Number of Sales
SELECT COUNT(1) AS Total_Sales FROM Retail_Sales_Analysis;

-- ✅ Unique Customer Count
SELECT COUNT(DISTINCT customer_id) AS Total_Customers FROM Retail_Sales_Analysis;

-- ✅ List of Product Categories
SELECT DISTINCT category AS Product_Category FROM Retail_Sales_Analysis;

-- 🔍 BUSINESS ANALYSIS & INSIGHTS
-- 🛍️ Q1: Sales on a Specific Date ('2022-11-05')
SELECT * FROM Retail_Sales_Analysis WHERE sale_date = '2022-11-05';

-- 👕 Q2: High Quantity Clothing Sales in November 2022
SELECT * 
FROM Retail_Sales_Analysis 
WHERE category = 'Clothing' 
  AND quantity >= 4 
  AND DATE_FORMAT(sale_date, '%Y-%m') = '2022-11';

-- 📈 Q3: Total Sales and Order Count by Product Category
SELECT 
    category, 
    SUM(total_sale) AS total_sales, 
    COUNT(1) AS total_orders 
FROM Retail_Sales_Analysis 
GROUP BY category;

-- 💄 Q4: Average Age of Beauty Product Buyers
SELECT 
    category, 
    ROUND(AVG(age), 2) AS avg_age 
FROM Retail_Sales_Analysis 
WHERE category = 'Beauty';

-- 💰 Q5: Transactions with High Total Sale (> 1000)
SELECT * 
FROM Retail_Sales_Analysis 
WHERE total_sale > 1000;

-- 📊 Q6: Transaction Counts by Gender and Category
SELECT 
    category, 
    gender, 
    COUNT(1) AS total_transactions 
FROM Retail_Sales_Analysis 
GROUP BY category, gender 
ORDER BY category;

-- 🏆 Q7: Best Selling Month (by Avg Sales) in Each Year
SELECT 
    year,
    month,
    avg_sale
FROM (
    SELECT 
        YEAR(sale_date) AS year,
        MONTH(sale_date) AS month,
        ROUND(AVG(total_sale), 2) AS avg_sale,
        RANK() OVER (PARTITION BY YEAR(sale_date) ORDER BY AVG(total_sale) DESC) AS ranking
    FROM Retail_Sales_Analysis
    GROUP BY YEAR(sale_date), MONTH(sale_date)
) AS ranked_months
WHERE ranking = 1;

-- 🥇 Q8: Top 5 Customers by Total Sales
SELECT 
    customer_id, 
    SUM(total_sale) AS total_sales 
FROM Retail_Sales_Analysis 
GROUP BY customer_id 
ORDER BY total_sales DESC 
LIMIT 5;

-- 🧍‍♂️ Q9: Unique Customer Count per Product Category
SELECT 
    category, 
    COUNT(DISTINCT customer_id) AS unique_customers 
FROM Retail_Sales_Analysis 
GROUP BY category;

-- ⏰ Q10: Shift-wise Order Volume (Morning, Afternoon, Evening)
WITH hourly_sale AS (
    SELECT *,
        CASE
            WHEN EXTRACT(HOUR FROM sale_time) < 12 THEN 'Morning'
            WHEN EXTRACT(HOUR FROM sale_time) BETWEEN 12 AND 17 THEN 'Afternoon'
            ELSE 'Evening'
        END AS shift
    FROM Retail_Sales_Analysis
)
SELECT 
    shift,
    COUNT(*) AS total_orders    
FROM hourly_sale
GROUP BY shift
ORDER BY FIELD(shift, 'Morning', 'Afternoon', 'Evening');

✅ Project Highlights

📌 Realistic retail dataset with fields like date, time, category, quantity, sales, and customer info.

🧹 Null-handling and data quality checks included.

📊 Analytical queries to extract performance insights and customer trends.

📆 Time-based breakdowns such as monthly averages and sales by shift.

🛠️ Tools Used

MySQL Workbench

SQL (Structured Query Language)

📌 Next Steps

You can extend this project by:

Creating visualizations in Tableau, Power BI, or Excel

Joining with marketing/spending datasets

Adding predictive models for sales forecasting (in Python or R)
