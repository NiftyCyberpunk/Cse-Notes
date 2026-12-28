# CTEs & Window Functions

## 1. Common Table Expressions (CTEs)

A **Common Table Expression (CTE)** is a temporary, named result set defined using the `WITH` clause. It exists only for the duration of a single `SELECT`, `INSERT`, `UPDATE`, or `DELETE` statement.

CTEs make complex queries much easier to read, debug, and maintain compared to deeply nested subqueries or derived tables.

```sql
WITH dept_avg AS (
    SELECT 
        dept_id,
        AVG(salary) AS avg_salary
    FROM employees
    GROUP BY dept_id
)
SELECT 
    e.emp_name,
    e.salary,
    d.avg_salary
FROM employees e
JOIN dept_avg d ON e.dept_id = d.dept_id
WHERE e.salary > d.avg_salary;
```

### Chaining Multiple CTEs
You can define multiple CTEs in a single `WITH` clause separated by commas, and later CTEs can reference earlier ones.

```sql
WITH active_employees AS (
    SELECT emp_id, emp_name, dept_id, salary
    FROM employees
    WHERE status = 'Active'
),
high_earners AS (
    SELECT *
    FROM active_employees
    WHERE salary > 80000
)
SELECT dept_id, COUNT(*) AS high_earner_count
FROM high_earners
GROUP BY dept_id;
```

---

## 2. Recursive CTEs

A **Recursive CTE** references itself to process **hierarchical or tree-structured data** (e.g., organizational charts, bill of materials, category trees, or generating number/date sequences).

It always consists of two parts combined with `UNION ALL`:
1. **Anchor Member:** The base query that starts the recursion (non-recursive).
2. **Recursive Member:** The query that references the CTE itself and terminates when no more rows are returned.

```sql
-- Example: Employee hierarchy (Org Chart) starting from the CEO
WITH RECURSIVE org_chart AS (
    -- 1. Anchor member (top-level manager with no manager)
    SELECT 
        emp_id,
        emp_name,
        manager_id,
        1 AS level
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    -- 2. Recursive member (joins employees to the previous level)
    SELECT 
        e.emp_id,
        e.emp_name,
        e.manager_id,
        oc.level + 1
    FROM employees e
    INNER JOIN org_chart oc ON e.manager_id = oc.emp_id
)
SELECT * FROM org_chart
ORDER BY level, emp_name;
```

> [!warning] Preventing Infinite Loops
> Always ensure your recursive member has a termination condition (or cycle check). Most RDBMS enforce a maximum recursion depth (e.g., `cte_max_recursion_depth` in MySQL or `MAXRECURSION` in SQL Server) to stop infinite loops.

---

## 3. Window Functions

A **Window Function** performs a calculation across a set of table rows that are related to the current row.

> [!info] Window Functions vs. `GROUP BY`
> * **`GROUP BY`** collapses multiple rows into a **single summary row** per group.
> * **Window Functions** compute an aggregated or analytical value **without collapsing rows**—every original row is preserved in the output.

### Basic Syntax
```sql
function_name([expression]) OVER (
    [PARTITION BY col1, ...]
    [ORDER BY col2 [ASC|DESC], ...]
    [window_frame_clause]
)
```

---

## 4. `PARTITION BY` & Window Frames

### `PARTITION BY`
Divides the result set into independent partitions (groups) before applying the window function. If omitted, the entire result set is treated as a single partition.

```sql
-- Show each employee's salary alongside their department's average salary
SELECT 
    emp_name,
    dept_id,
    salary,
    AVG(salary) OVER (PARTITION BY dept_id) AS dept_avg_salary
FROM employees;
```

### Window Frames
A **Window Frame** defines the exact subset of rows *within the current partition* to include in the calculation relative to the current row.

Syntax: `{ROWS | RANGE} BETWEEN <start_bound> AND <end_bound>`

Common frame bounds:
* `UNBOUNDED PRECEDING`: Start of the partition.
* `N PRECEDING`: $N$ rows before the current row.
* `CURRENT ROW`: The current row.
* `N FOLLOWING`: $N$ rows after the current row.
* `UNBOUNDED FOLLOWING`: End of the partition.

```sql
-- Running total and 3-day moving average of sales
SELECT 
    sale_date,
    amount,
    SUM(amount) OVER (
        ORDER BY sale_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_total,
    AVG(amount) OVER (
        ORDER BY sale_date
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
    ) AS moving_avg_3_days
FROM daily_sales;
```

> [!tip] `ROWS` vs. `RANGE`
> * `ROWS` counts physical rows relative to the current row.
> * `RANGE` groups rows with the same `ORDER BY` value (peers) together. When `ORDER BY` is specified without an explicit frame, the default is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`.

---

## 5. Ranking Window Functions

Used to assign a rank to each row within its partition based on the `ORDER BY` clause.

| Function | Behavior on Ties (e.g., salaries: 100, 90, 90, 80) |
| :--- | :--- |
| `ROW_NUMBER()` | Assigns a unique sequential integer: **1, 2, 3, 4** (breaks ties arbitrarily) |
| `RANK()` | Same rank for ties, **leaves gaps**: **1, 2, 2, 4** |
| `DENSE_RANK()` | Same rank for ties, **no gaps**: **1, 2, 2, 3** |

```sql
SELECT 
    emp_name,
    dept_id,
    salary,
    ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS row_num,
    RANK()       OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rnk,
    DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS dense_rnk
FROM employees;
```

> [!tip] Top-$N$ per Group Pattern (CTE + Window Function)
> Because window functions execute *after* `WHERE`, you cannot filter by them directly in `WHERE`. Wrap them in a CTE first:
> ```sql
> WITH ranked_emps AS (
>     SELECT 
>         emp_name, dept_id, salary,
>         DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rnk
>     FROM employees
> )
> SELECT emp_name, dept_id, salary
> FROM ranked_emps
> WHERE rnk <= 3;   -- Top 3 salaries per department
> ```

---

## 6. Value / Offset Window Functions

Used to access data from another row in the same partition without doing a `SELF JOIN`.

| Function | Description |
| :--- | :--- |
| `LAG(col, n, default)` | Returns the value of `col` from $n$ rows **before** the current row (default $n=1$). |
| `LEAD(col, n, default)` | Returns the value of `col` from $n$ rows **after** the current row (default $n=1$). |
| `FIRST_VALUE(col)` | Returns the value of `col` from the **first row** in the window frame. |
| `LAST_VALUE(col)` | Returns the value of `col` from the **last row** in the window frame. |

```sql
-- Month-over-month revenue comparison using LAG and LEAD
SELECT 
    month,
    revenue,
    LAG(revenue, 1, 0) OVER (ORDER BY month) AS prev_month_rev,
    revenue - LAG(revenue, 1, 0) OVER (ORDER BY month) AS rev_change,
    LEAD(revenue, 1) OVER (ORDER BY month) AS next_month_rev
FROM monthly_revenue;
```

### The `LAST_VALUE()` Frame Trap
```sql
SELECT 
    emp_name,
    dept_id,
    salary,
    FIRST_VALUE(emp_name) OVER (
        PARTITION BY dept_id ORDER BY salary DESC
    ) AS highest_paid,
    LAST_VALUE(emp_name) OVER (
        PARTITION BY dept_id ORDER BY salary DESC
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) AS lowest_paid
FROM employees;
```

> [!warning] Always Specify the Frame for `LAST_VALUE()`
> Without `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`, the default window frame ends at `CURRENT ROW`, causing `LAST_VALUE()` to simply return the current row's value instead of the true last row in the partition.


---
## Navigation
* Previous: [[04 - Subqueries & Predicate Operators]]
* Next: [[06 - Views & Procedural SQL Objects]]

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[02 - Querying, Filtering & Aggregation]] — GROUP BY vs. Window Function execution order
- [[04 - Execution Plans & Performance Trade-offs]] — Analyzing CTE and sort costs with EXPLAIN ANALYZE
<!-- DBMS-LINKS-END -->
