# SQL Summative Lab: Customer, Sales and Movie Analysis

**Author:** Bashir Omondi Nuru · Moringa School Data Science

SQL queries run from Python (`sqlite3` + `pandas`) to answer business questions for a wholesaler of scale-model cars, motorcycles and planes, plus a first exploration of an IMDB movie database.

## Part 1: Model-car wholesaler (`data.sqlite`)

| Business question | SQL used |
|---|---|
| Which California customers qualify for a limited-edition promotion (credit limit over 25,000)? | `WHERE`, `CAST` (credit limits are stored as text) |
| Which international customers fit a "collectables" campaign? | `WHERE ... LIKE '%Collect%'` |
| What is the average credit limit by US state? (bar chart) | `GROUP BY`, `AVG` |
| Who are the top 10 customers by total payments? (bar chart) | `JOIN`, `SUM`, `ORDER BY ... LIMIT` |
| Which products has each customer bought 10+ units of? | Multi-table `JOIN`s, `HAVING` |
| Do product lines with more products sell more units? (scatter plot) | `JOIN`, `COUNT(DISTINCT ...)` |
| Which employees work in offices with fewer than 5 staff, and who supervises them? | Subquery with `HAVING`, self-join |

The database schema is shown in [ERD.png](ERD.png).

## Part 2: IMDB movies, 2010–2019

Scoping and cleaning the `movie_basics` and `movie_ratings` tables (about 146,000 titles, 73,900 rated), excluding titles dated after 2019, splitting multi-genre labels, and comparing genres by average rating and audience votes.

The IMDB database (`im.db`) is not included because of its size; put the course's `im*.zip` file in this folder and the notebook will extract it.

## How to run

```bash
pip install pandas matplotlib seaborn jupyter
jupyter notebook sql_summative_lab.ipynb
```

## Skills shown

SQL (`SELECT`, `WHERE`, `JOIN`, `GROUP BY`, `HAVING`, subqueries, self-joins, type casting) · pandas · Matplotlib · Seaborn
