# Practical SQL for Data Science

## Learning path
1. Relational concepts, tables, rows, keys, constraints, and normalization.
2. SELECT, aliases, WHERE, ORDER BY, LIMIT, DISTINCT.
3. Aggregation with COUNT/SUM/AVG, GROUP BY, HAVING.
4. INNER/LEFT/RIGHT joins and join cardinality.
5. Subqueries, CTEs, CASE, NULL handling, and set operations.
6. Window functions: ROW_NUMBER, RANK, LAG/LEAD, rolling aggregates.
7. Date/time functions, text operations, and data type conversion.
8. Indexes, query plans, transactions, and safe updates.

## Example: monthly revenue
```sql
SELECT
    DATE_TRUNC('month', order_date) AS month,
    SUM(quantity * unit_price) AS revenue,
    COUNT(DISTINCT customer_id) AS customers
FROM orders
WHERE status = 'completed'
GROUP BY DATE_TRUNC('month', order_date)
ORDER BY month;
```

## Practice dataset schema
- customers(customer_id, signup_date, region)
- orders(order_id, customer_id, order_date, status)
- order_items(order_id, product_id, quantity, unit_price)
- products(product_id, category)

## Exercises
- Find monthly revenue and month-over-month change.
- Identify customers with repeat purchases.
- Rank products by revenue within each category.
- Calculate a 7-day rolling order count.
- Diagnose a join that unexpectedly multiplies rows.

## Safety and performance
Use parameterized queries for user input, avoid SELECT * in production analysis, inspect query plans for expensive operations, and use transactions for multi-step updates.

## Acceptance checklist
- [ ] Exercises include expected result descriptions.
- [ ] Solutions explain join keys and NULL behavior.
- [ ] Window-function examples include partition/order semantics.
- [ ] SQL dialect is stated for non-portable functions.