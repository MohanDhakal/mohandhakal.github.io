---
title: "Window Functions in PostgreSQL"
description: "How window functions differ from aggregates, and how to use OVER, PARTITION BY, LAG and RANK to solve real problems on the dvdrental database, with worked queries and output walk-throughs."
date: "2026-12-05"
tags:
  - PostgreSQL
  - SQL
  - Window Functions
  - Query Optimization
---

A window function performs a calculation across a set of rows that are related to the current row. Unlike aggregate functions such as `sum()` or `avg()`, a window function **does not collapse rows**. Every input row still appears in the result, and the calculated value is attached to it.

That one property is what makes window functions so useful. we can compare a row against its group, against the row before it, or against its rank, all without losing the detail of the row itself.

In this article we build up from a plain aggregate query to three practical window function use cases, step by step:

1. Keep row-level detail next to an aggregate (`count() OVER`).
2. Compare a row with the previous one (`LAG`).
3. Rank rows inside groups and pick the top *n* (`RANK`).

All examples use the **dvdrental** sample database, which models a DVD rental business with two stores. The queries assume the tables live in a schema named `dvdrental`.

## Syntax of window function

Before the examples, let's look at its syntax:

```sql
function_name(args) OVER (
    PARTITION BY column_a, column_b   -- optional: split rows into groups
    ORDER BY column_c                 -- optional: order rows inside each group
    frame_clause                      -- optional: which rows around the current one to use
)
```

- **`function_name`** is an aggregate (`sum`, `count`, `avg`, ...), a ranking function (`rank`, `dense_rank`, `row_number`), or a value function (`lag`, `lead`, `first_value`, ...).
- **`OVER`** is what turns the function into a window function. Without it, `count()` is a regular aggregate.
- **`PARTITION BY`** divides the rows into independent groups, called partitions. The function restarts for every partition. Leave it out and the whole result set is a single partition.
- **`ORDER BY`** orders the rows inside each partition. Functions such as `rank` and `lag` need it, because "previous" and "first" only mean something with an order.

An important note: window functions are evaluated **after** `WHERE`, `GROUP BY` and `HAVING`, but **before** the final `ORDER BY` and `LIMIT`. That has a practical consequence we will run into in the last example: we cannot filter on a window function's result in `WHERE`.

## Step 1: Understand the aggregate function first

Let's start with the familiar behaviour so the contrast is clear. We take two tables, `film` and `inventory`, and find out how many copies of each film each store holds.

To do that we join `film` to `inventory` and count inventory rows, grouping by `film_id` and `store_id`.

```sql
select
    f.film_id,
    f.title,
    i.store_id,
    f.release_year,
    count(i.inventory_id) as total_stock
from dvdrental.film f
left join dvdrental.inventory i
    on f.film_id = i.film_id
group by f.film_id, i.store_id
order by f.film_id;
```

Run it in the `dvdrental` database and we get this:


<figure>
  <img src="articles/PostgreSQL/images/window-functions/total_stocks_per_film_per_store.png" alt="Stock inventory per film per store">
  <figcaption>Fig. 1: Stock inventory per film per store.</figcaption>
</figure>

A few things to notice:
- `ACADEMY DINOSAUR` (film 1) appears **twice**, once for store 1 and once for store 2, each with a stock of 4. The many inventory rows for that film have been collapsed into one row per store.
- `film_id` is the primary key of `film`, so PostgreSQL lets us select `f.title` and `f.release_year` without adding them to `GROUP BY`. They are functionally dependent on `film_id`.
- We used a `LEFT JOIN`, so a film with no inventory at all would still appear, with a `NULL` store and a stock of `0`.

This is the defining behavior of `GROUP BY`: the columns of the table we grouped by were preserved, but everything from `inventory` was collapsed. That is fine until we need more of that detail back.

## Step 2: A classic window function problem

Now let's extend the problem. Besides the stock, we also want the **location of each store**, to see which location is actively renting DVDs and which one is the slowest.

The address lives in the `address` table, reached through `store`. If we add it to the query above, we have two bad options:

- Add `a.address` and `i.inventory_id` to `GROUP BY`. The group is now so fine-grained that every count becomes `1`.
- Leave them out and lose them. They cannot be selected without being grouped or aggregated.

What we actually want is *"keep every inventory row, and show the stock total for its film and store next to it"*. That is where the parition by becomes useful.
```sql
select
    f.film_id,
    f.title as film_title,
    i.inventory_id,
    a.address as store_address,
    count(i.inventory_id) over (partition by f.film_id, i.store_id) as total_stock
from dvdrental.film f
left join dvdrental.inventory i
    on f.film_id = i.film_id
left join dvdrental.store s
    on i.store_id = s.store_id
left join dvdrental.address a
    on s.address_id = a.address_id;
```

### What changed

- We joined two more tables: `store`, and then `address` to extract the store's street address.
- `count(...)` is no longer collapsing anything, because it has an `OVER (...)` clause.
- `partition by f.film_id, i.store_id` tells PostgreSQL to count inventory rows **separately for each film and store combination**, then write that count onto every row of the combination.

The result:

<figure>
  <img src="articles/PostgreSQL/images/window-functions/stock_per_film_with_store_info.png" alt="Window function preserving row detail">
  <figcaption>Fig. 2: A window function preserves the additional information of each row, without collapsing records from the result set.</figcaption>
</figure>


Film 1 now shows one row per physical inventory item (`inventory_id` 1 to 4 at `47 MySakila Drive`, 5 to 8 at `28 MySQL Boulevard`). Every row carries `total_stock = 4`, the count for its own film and store.

Compare Fig. 1 and Fig. 2. In Fig. 1 the answer came with fewer rows. In Fig. 2 the row count is unchanged and the answer is added as an extra column. From here, comparing stores is easy, because the address and the stock are side by side.

> **Important Note:** If we only need one row per film and store, use `GROUP BY` (Step 1). Reach for a window function when we need the aggregate **and** the individual rows together.

## Step 3: Month over month revenue with `LAG`

Window functions are not only about counting. Because `ORDER BY` inside `OVER` gives rows a sequence, we can look at neighbouring rows. `LAG(expr)` returns the value of `expr` from the **previous row** in the partition, and `LEAD(expr)` returns it from the next row.

Let's define a new problem: **analyze the month-over-month revenue of each film.** We want three things:

1. The `film_id`, its revenue and the payment date for each rental.
2. Payment dates converted to a month, so we can group them properly.
3. The difference in revenue between each month and the previous one, so we can see whether the film is trending up or down.

Run the query below:

```sql
WITH film_revenue AS (
    SELECT
        f.film_id,
        f.title AS film_name,
        DATE_TRUNC('month', p.payment_date) AS revenue_month,
        SUM(p.amount) AS revenue
    FROM dvdrental.film f
    JOIN dvdrental.inventory i
        ON f.film_id = i.film_id
    JOIN dvdrental.rental r
        ON i.inventory_id = r.inventory_id
    JOIN dvdrental.payment p
        ON r.rental_id = p.rental_id
    GROUP BY
        f.film_id,
        DATE_TRUNC('month', p.payment_date)
)
SELECT
    film_id,
    film_name,
    revenue_month,
    revenue,
    revenue - COALESCE(
        LAG(revenue) OVER (
            PARTITION BY film_id
            ORDER BY revenue_month
        ), 0
    ) AS revenue_difference
FROM film_revenue
ORDER BY film_id, revenue_month;
```

### How it works

**The CTE (`film_revenue`).** The first half is an ordinary aggregate. We walk from `film` to `inventory` to `rental` to `payment`, truncate each payment date to the first day of its month with `DATE_TRUNC('month', ...)`, and sum the amounts. The result is one row per film per month. Putting this in a Common Table Expression keeps the final query readable and lets us run a window function on top of already-aggregated rows.

**The window (`LAG`).** In the outer query:

- `PARTITION BY film_id` means each film is compared only with itself. When the film changes, the "previous row" resets.
- `ORDER BY revenue_month` puts each film's months in chronological order.
- `LAG(revenue)` fetches the previous month's revenue for that film.

`revenue - LAG(revenue)` is then the change from one month to the next.

**The `COALESCE`.** A film's first month has no previous row, so `LAG` returns `NULL`, and `revenue - NULL` would be `NULL`. `COALESCE(..., 0)` treats "no previous month" as zero revenue, so the first difference equals the revenue itself.

<figure>
  <img src="articles/PostgreSQL/images/window-functions/revenue_trend_month_by_month.png" alt="LAG showing month-by-month revenue change">
  <figcaption>Fig. 3: Using the `lag` window function to compare the performance of a film month by month.</figcaption>
</figure>

### Reading the output

Take `ACADEMY DINOSAUR` (film 1):

| revenue_month | revenue | revenue_difference | How it is calculated |
|---|---|---|---|
| 2005-05-01 | 2.98 | 2.98 | `2.98 - 0` (no previous month) |
| 2005-06-01 | 3.97 | 0.99 | `3.97 - 2.98` |
| 2005-07-01 | 10.91 | 6.94 | `10.91 - 3.97` |
| 2005-08-01 | 18.91 | 8.00 | `18.91 - 10.91` |

Revenue grew every month. Now look at `ACE GOLDFINGER` (film 2). It earned 14.98 in July 2005, 32.96 in August 2005, and then 4.99 in February 2006, which produces a difference of `-27.97` (`4.99 - 32.96`).

### Important Note: "previous row" is not "previous month"

`LAG` looks at the previous **row**, not the previous calendar month. Film 2 has no rows for September 2005 through January 2006, so the February 2006 row is compared against August 2005. The `-27.97` is correct as "change since the last month with revenue", but it is not strictly month over month. If we need a true calendar comparison,we can  generate the full month series with `generate_series` and left join our revenue onto it, so that quiet months show up as zero.

### Variation: by store

The goal we started with was analysis per store. The query above rolls every store together. To split it, carry `store_id` through the CTE and add it to the partition:

```sql
-- sketch: add i.store_id to the SELECT and GROUP BY of the CTE, then:
LAG(revenue) OVER (
    PARTITION BY film_id, store_id
    ORDER BY revenue_month
)
```

## Step 4: Top *n* customers by rental frequency

For our last case we want the **top 3 customers by number of rentals in each store**. This needs a ranking function.

```sql
with rentals_by_customer as (
    select
        r.customer_id,
        r.staff_id,
        count(p.rental_id) as rental_counts,
        sum(p.amount) as total_rental_amount
    from dvdrental.rental r
    join dvdrental.payment p
        on r.rental_id = p.rental_id
    group by r.customer_id, r.staff_id
),
rentals_of_customer_by_store as (
    select
        stf.store_id,
        rbc.customer_id,
        rbc.rental_counts,
        rbc.total_rental_amount,
        rank() over (
            partition by stf.store_id
            order by rbc.rental_counts desc
        ) as rank_num
    from rentals_by_customer rbc
    join dvdrental.staff stf
        on rbc.staff_id = stf.staff_id
)
-- top 3 customers by rental count in each store
select *
from rentals_of_customer_by_store
where rank_num <= 3;
```

### Walking through the query

This query uses two CTEs chained together, each doing one job.

**1. `rentals_by_customer`: aggregate.** We join `rental` to `payment` and group by customer and staff member. For each pair we get `rental_counts` (how many paid rentals) and `total_rental_amount` (how much money). The `rental` table does not store a store directly, but it does store `staff_id`, the employee who handled the rental. That is our route to a store.

**2. `rentals_of_customer_by_store`: rank.** We join to `staff` to translate `staff_id` into `store_id`. Then comes the window function:

```sql
rank() over (partition by stf.store_id order by rbc.rental_counts desc)
```

- `partition by stf.store_id` ranks customers **within each store**, restarting at 1 for every store.
- `order by rbc.rental_counts desc` puts the most frequent renter first.
- `rank()` assigns the position.

**3. The final filter.** `where rank_num <= 3` keeps the top three per store.

This is also why we needed the CTE. A window function cannot be used in `WHERE` directly, because `WHERE` runs before window functions are computed. The ranking has to be calculated in an inner query, so the outer query can filter on the finished `rank_num` column.

<figure>
  <img src="articles/PostgreSQL/images/window-functions/top_3_customers_by_store.png" alt="Top 3 customers per store">
  <figcaption>Fig. 4: Top 3 customers of each store, based on their rental frequency.</figcaption>
</figure>

### Reading the output, and why ties matter

Store 1 has one clear leader: customer 236 with 27 rentals, rank 1. Customers 137 and 144 both have 24 rentals, so both are rank **2**. In store 2, four customers (138, 148, 526 and 38) all have 24 rentals, so all four are rank **1**.

That is how `rank()` treats ties: equal values share a rank, and the next rank is skipped. This is also why the result has 7 rows, not 6. "Top 3" means "rank 3 or better", and ties can push the row count above 3 per store.

We can choose the tie behaviour by picking a different ranking function:

| Function | Ties | Example for counts 27, 24, 24, 20 |
|---|---|---|
| `row_number()` | Never ties; breaks them arbitrarily | 1, 2, 3, 4 |
| `rank()` | Ties share a rank; gaps follow | 1, 2, 2, 4 |
| `dense_rank()` | Ties share a rank; no gaps | 1, 2, 2, 3 |

If we need *exactly* three customers per store, use `row_number()` and add a tiebreaker to the `ORDER BY` (for example `rbc.total_rental_amount desc`) so the result is deterministic.

### A note on "store"

Here the store comes from the staff member who processed the rental, not from the customer's home store. In `dvdrental`, each staff member belongs to a single store, so this works as a "where was the rental handled" measure.

## Conclusion

Window functions let's us calculate across related rows **without giving up the rows themselves**. In this article we used them to:

- keep inventory detail next to a per-store total, using `count() OVER (PARTITION BY ...)`;
- compare each month's revenue with the previous one, using `LAG`;
- rank customers inside each store and select the top *n*, using `RANK`.

Window functions fall into a few families:

| Family | Examples | Typical use |
|---|---|---|
| Aggregate | `SUM`, `COUNT`, `AVG`, `MIN`, `MAX` | Group totals next to row detail, running totals |
| Ranking | `RANK`, `DENSE_RANK`, `ROW_NUMBER`, `NTILE` | Top *n* per group, deduplication, percentiles |
| Value / offset | `LAG`, `LEAD`, `FIRST_VALUE`, `LAST_VALUE` | Period-over-period change, patterns over time |

Making window queries easier to write and maintain:

- **Aggregate first in a CTE, then window on top.** It keeps each step small and readable, as in Steps 3 and 4.
- **Filter on window results in an outer query.** `WHERE` cannot see them.
- **Always give ranking functions an `ORDER BY`**, and add a tiebre`aker when needing a stable results.
- **Name repeated windows** with the `WINDOW` clause, for example `WINDOW w AS (PARTITION BY store_id ORDER BY rental_counts DESC)`, then write `rank() OVER w`.
