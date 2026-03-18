# SQL Customer Spending Analysis

## 📊 Project Overview

This project analyzes customer payment data using SQL. The goal is to understand total revenue and identify top customers based on their spending behavior.

## 🛠️ Tools Used

* SQL (PostgreSQL)
* DVD Rental Dataset

## 📈 Key Queries

### 1. Total Revenue for February 2007

```sql
SELECT SUM(amount)
FROM payment
WHERE payment_date 
BETWEEN '2007-02-01' AND '2007-02-28';
```

**Insight:**
The total revenue generated in February 2007 was **8351.84**.

---

### 2. Top 10 Customers by Total Spending

```sql
SELECT c.first_name, 
       c.last_name, 
       SUM(p.amount) AS total_spent
FROM customer c
JOIN payment p 
ON c.customer_id = p.customer_id
GROUP BY c.first_name, c.last_name
ORDER BY total_spent DESC
LIMIT 10;
```

**Insight:**
This query identifies the top 10 customers based on total spending, helping highlight the most valuable customers.

---

## 💡 Skills Demonstrated

* SQL Joins
* Aggregations (SUM)
* Filtering with WHERE and BETWEEN
* Grouping and Sorting (GROUP BY, ORDER BY)
* Data Analysis and Insight Extraction

---

## 🚀 Purpose

This project is part of my data analytics learning journey, showcasing my ability to analyze datasets and extract meaningful insights using SQL.

---

## 📌 Future Improvements

* Add more advanced queries (window functions, CTEs)
* Visualize results using Python or Tableau
* Expand analysis to include trends over time
