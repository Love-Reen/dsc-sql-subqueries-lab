# SQL Subqueries: Customer, Product and Sales-Rep Analysis

Five SQL questions about a model-car retailer's sales data, answered with subqueries, multi-table joins and aggregation. The queries run in Python via `sqlite3` and `pandas.read_sql`.

![schema](images/Database-Schema.png)

| Question | Techniques |
|---|---|
| Rewrite a `JOIN` (customers with orders on 2003-01-31) as a subquery | `WHERE … IN (SELECT …)` |
| Number of orders per product, ranked by units sold | `JOIN`, `COUNT`, `ORDER BY SUM(...)` |
| Number of distinct customers per product | `COUNT(DISTINCT …)` across 4 tables |
| Sales reps who sold products ordered by fewer than 20 customers | 5-table join + aggregated subquery with `HAVING COUNT(DISTINCT …) < 20` |
| Sales reps whose customers average over \$15k credit limit, with customer counts | subquery with `GROUP BY … HAVING AVG(...)` |

**Example insight:** the *1992 Ferrari 360 Spider red* is the most widely bought product, ordered by 40 different customers.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook index.ipynb
```

*Originally a Flatiron School / Moringa School SQL lab, completed.*
