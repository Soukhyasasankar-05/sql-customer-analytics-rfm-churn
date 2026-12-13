# Customer Analytics in SQL: RFM Segmentation & Churn

SQL analysis built alongside my NextGen CRM project (K-Means customer segmentation on the UCI Online Retail dataset). It reproduces the RFM feature engineering and churn-per-segment analysis entirely in SQL.

## Skills demonstrated
- Schema design, indexes, views
- Data cleaning (cancellations, invalid qty/price, missing customers)
- Aggregations, GROUP BY, CASE, subqueries, CTEs
- Joins and self-joins (days between orders)
- Window functions: LAG, RANK, ROW_NUMBER, NTILE
- RFM scoring, rule-based segmentation, churn rate, cohort retention

## Run
    sqlite3 retail.db < sql_project.sql

The file creates the table, loads sample data, and runs 13 queries (Q1-Q13).
To use the real dataset, load the UCI Online Retail CSV into `online_retail` and skip the INSERT block.

## Note
The bundled rows are a small synthetic sample with the same columns as the UCI dataset, so results are illustrative.
