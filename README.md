# 📊 Superstore Sales Analytics — SQL Project

**Author:** Rohan Kumar Jha  
**Tools Used:** MySQL Command Line Client, MySQL Workbench  
**Dataset:** [Sample Superstore (CSV) (Kaggle)](https://www.kaggle.com/datasets/laibaanwer/superstore-sales-dataset)

---

## 🧩 1. Project Overview

This project analyses the Sample Superstore dataset using SQL to extract business insights and demonstrate SQL proficiency through:

- Data import using MySQL Command Line
- Data validation in MySQL Workbench
- 10 Basic SQL Analysis Tasks
- 15 Advanced SQL / Data Science Tasks
- Clean, structured reporting

---

## 🧩 2. Database & Table Setup

```sql
-- Create and select the database
CREATE DATABASE superstore;
USE superstore;
```

---

## 🧩 3. Importing the Dataset Using CMD

```sql
USE superstore;

LOAD DATA LOCAL INFILE 'C:\\Users\\itsro\\OneDrive\\Desktop\\Sample.csv'
INTO TABLE orders
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 ROWS;
```

---

## 🔍 4. Data Validation in MySQL Workbench

```sql
-- Display first 5 rows
SELECT * FROM orders LIMIT 5;

-- Count total rows
SELECT COUNT(*) FROM orders;
```

---

## 📘 5. Basic SQL Analysis (10 Tasks)

#### Task 1 — Top 5 product categories by revenue
```sql
SELECT category, SUM(sales) AS total_revenue
FROM orders
GROUP BY category
ORDER BY total_revenue DESC
LIMIT 5;
```

#### Task 2 — Percentage of unprofitable orders
```sql
SELECT
  (SUM(CASE WHEN profit < 0 THEN 1 ELSE 0 END) * 100.0 / COUNT(*))
    AS unprofitable_order_percentage
FROM orders;
```

#### Task 3 — Average Order Value (AOV)
```sql
SELECT SUM(sales) / COUNT(DISTINCT order_id) AS average_order_value
FROM orders;
```

#### Task 4 — Region with highest customer density
```sql
SELECT region, COUNT(DISTINCT customer_id) AS customer_count
FROM orders
GROUP BY region
ORDER BY customer_count DESC;
```

#### Task 5 — Most common shipping mode + avg delivery time
```sql
SELECT ship_mode, COUNT(*) AS usage_count,
  AVG(DATEDIFF(ship_date, order_date)) AS avg_delivery_days
FROM orders
GROUP BY ship_mode
ORDER BY usage_count DESC;
```

#### Task 6 — Top 10 customers by lifetime value
```sql
SELECT customer_id, customer_name, SUM(sales) AS lifetime_value
FROM orders
GROUP BY customer_id, customer_name
ORDER BY lifetime_value DESC
LIMIT 10;
```

#### Task 7 — Monthly sales trend
```sql
SELECT DATE_FORMAT(order_date, '%Y-%m') AS month,
  SUM(sales) AS total_sales
FROM orders
GROUP BY month
ORDER BY month;
```

#### Task 8 — Low-volume products
```sql
SELECT product_id, product_name, SUM(quantity) AS total_quantity_sold
FROM orders
GROUP BY product_id, product_name
HAVING SUM(quantity) < 20
ORDER BY total_quantity_sold ASC;
```

#### Task 9 — Category-wise profit margin
```sql
SELECT category,
  SUM(profit) / SUM(sales) AS profit_margin
FROM orders
GROUP BY category
ORDER BY profit_margin DESC;
```

#### Task 10 — High-discount orders
```sql
SELECT *
FROM orders
WHERE discount > 0.3
ORDER BY discount DESC;
```

---

## 🔥 6. Advanced SQL / Data Science Tasks (15 Tasks)

#### Task 1 — RFM Segmentation
```sql
WITH rfm AS (
  SELECT customer_id,
    MAX(order_date) AS last_purchase,
    COUNT(order_id) AS frequency,
    SUM(sales) AS monetary
  FROM orders
  GROUP BY customer_id
)
SELECT customer_id,
  DATEDIFF(CURDATE(), last_purchase) AS recency,
  frequency,
  monetary
FROM rfm;
```

#### Task 2 — Cohort Retention Table
```sql
WITH cohort AS (
  SELECT customer_id,
    DATE_FORMAT(MIN(order_date), '%Y-%m-01') AS cohort_month
  FROM orders
  GROUP BY customer_id
),
activity AS (
  SELECT customer_id,
    DATE_FORMAT(order_date, '%Y-%m-01') AS activity_month
  FROM orders
)
SELECT cohort_month, activity_month,
  COUNT(DISTINCT activity.customer_id) AS active_customers
FROM cohort
JOIN activity USING (customer_id)
GROUP BY cohort_month, activity_month
ORDER BY cohort_month, activity_month;
```

#### Task 3 — Hidden Gem Products
```sql
WITH product_stats AS (
  SELECT product_id, product_name,
    SUM(sales) AS total_sales,
    SUM(profit) AS total_profit,
    AVG(profit / NULLIF(sales, 0)) AS avg_margin
  FROM orders
  GROUP BY product_id, product_name
)
SELECT *
FROM product_stats
WHERE total_sales < (SELECT AVG(total_sales) FROM product_stats)
  AND avg_margin > (SELECT AVG(avg_margin) FROM product_stats)
ORDER BY avg_margin DESC;
```

#### Task 4 — Sales Anomaly Detection
```sql
WITH stats AS (
  SELECT AVG(sales) AS avg_sales,
    STDDEV(sales) AS std_sales
  FROM orders
)
SELECT o.*
FROM orders o, stats s
WHERE o.sales > s.avg_sales + 2 * s.std_sales
   OR o.sales < s.avg_sales - 2 * s.std_sales;
```

#### Task 5 — Customer Feature Engineering Table
```sql
CREATE TABLE customer_features AS
SELECT customer_id,
  COUNT(order_id) AS total_orders,
  SUM(sales) AS total_spend,
  AVG(discount) AS avg_discount,
  MAX(order_date) AS last_purchase_date,
  DATEDIFF(CURDATE(), MAX(order_date)) AS days_since_last_purchase,
  COUNT(CASE WHEN profit < 0 THEN 1 END) AS loss_orders,
  COUNT(DISTINCT category) AS category_diversity
FROM orders
GROUP BY customer_id;
```

#### Task 6 — Customer Churn Risk
```sql
SELECT
  customer_id,
  DATEDIFF(CURDATE(), MAX(order_date)) AS days_since_last_purchase,
  CASE
    WHEN DATEDIFF(CURDATE(), MAX(order_date)) > 3300 THEN 'Very High Risk'
    WHEN DATEDIFF(CURDATE(), MAX(order_date)) BETWEEN 3101 AND 3300 THEN 'High Risk'
    WHEN DATEDIFF(CURDATE(), MAX(order_date)) BETWEEN 2950 AND 3100 THEN 'Medium Risk'
    ELSE 'Low Risk'
  END AS churn_risk
FROM orders
GROUP BY customer_id;
```

#### Task 7 — Category Seasonality
```sql
SELECT category,
  DATE_FORMAT(order_date, '%m') AS month,
  SUM(sales) AS total_sales
FROM orders
GROUP BY category, month
ORDER BY category, month;
```

#### Task 8 — Segment Profitability
```sql
SELECT segment,
  SUM(sales) AS total_sales,
  SUM(profit) AS total_profit,
  SUM(profit) / SUM(sales) AS profit_margin
FROM orders
GROUP BY segment
ORDER BY profit_margin DESC;
```

#### Task 9 — Shipping Delay Analysis
```sql
SELECT ship_mode,
  AVG(DATEDIFF(ship_date, order_date)) AS avg_delay
FROM orders
GROUP BY ship_mode
ORDER BY avg_delay DESC;
```

#### Task 10 — Top 1% High-Value Customers
```sql
WITH customer_spend AS (
  SELECT customer_id, SUM(sales) AS total_spend
  FROM orders
  GROUP BY customer_id
),
ranked AS (
  SELECT
    customer_id,
    total_spend,
    ROW_NUMBER() OVER (ORDER BY total_spend) AS rn,
    COUNT(*) OVER () AS total_rows
  FROM customer_spend
)
SELECT customer_id, total_spend
FROM ranked
WHERE rn >= total_rows * 0.99;
```

#### Task 11 — Discount vs Profit Relationship
```sql
SELECT discount, AVG(profit) AS avg_profit
FROM orders
GROUP BY discount
ORDER BY discount;
```

#### Task 12 — Monthly Forecasting Base Table
```sql
CREATE TABLE monthly_sales AS
SELECT DATE_FORMAT(order_date, '%Y-%m-01') AS month,
  SUM(sales) AS total_sales,
  SUM(quantity) AS total_quantity,
  SUM(profit) AS total_profit
FROM orders
GROUP BY month
ORDER BY month;
```

---

## 🧩 7. Conclusion

This project demonstrates strong SQL capabilities across a full analytics pipeline.

**Through this project, we explored:**
- Business analytics & revenue insights
- Customer segmentation (RFM)
- Cohort retention analysis
- Anomaly detection
- Feature engineering
- Churn risk scoring
- Category seasonality
- Segment & shipping profitability
- Forecasting preparation

**SQL capabilities demonstrated:**
- Data import & validation
- Aggregations and grouping
- Window functions (ROW_NUMBER, COUNT OVER)
- CTEs (WITH clause)
- Ranking, seasonality, and forecasting preparation
- Analytical storytelling
