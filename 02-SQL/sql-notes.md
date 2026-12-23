# SQL for Data Analysts

A relational database stores records in tables. A primary key uniquely identifies a row; a foreign key links tables. A view is a saved query.

## Query basics
```sql
SELECT customer_id, city
FROM customers
WHERE is_active = 1
ORDER BY city
LIMIT 10;
```

## Aggregation and HAVING
```sql
SELECT city, COUNT(*) AS customer_count
FROM customers
GROUP BY city
HAVING COUNT(*) >= 5
ORDER BY customer_count DESC;
```

## Joins
```sql
SELECT o.order_id, c.customer_name
FROM orders o
LEFT JOIN customers c ON c.customer_id = o.customer_id;
```

## CASE, CTE and window function
```sql
WITH customer_sales AS (
  SELECT customer_id, SUM(total_amount) AS sales
  FROM orders GROUP BY customer_id
)
SELECT customer_id, sales,
       DENSE_RANK() OVER (ORDER BY sales DESC) AS sales_rank
FROM customer_sales;
```

## View
```sql
CREATE VIEW vw_monthly_sales AS
SELECT YEAR(order_date) AS sales_year,
       MONTH(order_date) AS sales_month,
       SUM(total_amount) AS revenue
FROM orders
GROUP BY YEAR(order_date), MONTH(order_date);
```

Master SELECT, WHERE, NULL, IN, BETWEEN, LIKE, ORDER BY, LIMIT, aggregates, GROUP BY, HAVING, INNER/LEFT/RIGHT joins, subqueries, CTEs, CASE, date functions, views, keys and window functions (ROW_NUMBER, RANK, LAG, LEAD).

## Practice
Find monthly revenue, customers without orders, top products, above-average customers, product rank within category and repeat purchase frequency. Check joins for row multiplication and reconcile totals.
