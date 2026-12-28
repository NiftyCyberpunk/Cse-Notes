# Querying, Filtering & Aggregation

## 1. The `SELECT` Statement

The `SELECT` statement (part of **DQL – Data Query Language**) retrieves data from one or more tables.

```sql
-- Retrieve all columns (avoid in production queries)
SELECT * FROM employees;

-- Retrieve specific columns
SELECT emp_id, emp_name, salary FROM employees;

-- Retrieve unique values only using DISTINCT
SELECT DISTINCT department FROM employees;

-- Using column aliases (AS) and computed expressions
SELECT 
    emp_name AS employee,
    salary * 12 AS annual_salary
FROM employees;
```

> [!tip] Limiting Results
> To preview data or fetch top-$N$ rows, use `LIMIT` (MySQL/PostgreSQL) or `TOP` (SQL Server):
> ```sql
> SELECT emp_name, salary FROM employees LIMIT 5;
> ```

---

## 2. The `WHERE` Clause

The `WHERE` clause filters **individual rows** before any grouping or sorting occurs. Only rows for which the condition evaluates to `TRUE` are returned.

```sql
SELECT emp_name, department, salary
FROM employees
WHERE department = 'Engineering' AND salary > 75000;
```

---

## 3. Operators and Conditions

### Comparison & Logical Operators
| Category | Operators | Example |
| :--- | :--- | :--- |
| **Comparison** | `=`, `!=` or `<>`, `<`, `>`, `<=`, `>=` | `salary >= 50000` |
| **Logical** | `AND`, `OR`, `NOT` | `dept = 'IT' AND NOT status = 'Inactive'` |

> [!info] Operator Precedence
> `NOT` is evaluated first, followed by `AND`, and then `OR`. Always use **parentheses `()`** when mixing `AND` and `OR` to make your intent explicit.

### Range, List, Pattern & Null Operators
```sql
-- BETWEEN (inclusive of both endpoints)
SELECT emp_name, salary FROM employees
WHERE salary BETWEEN 50000 AND 80000;

-- IN / NOT IN (matches any value in a list)
SELECT emp_name, department FROM employees
WHERE department IN ('Engineering', 'Data Science', 'Product');

-- LIKE (pattern matching: % = 0 or more chars, _ = exactly 1 char)
SELECT emp_name FROM employees
WHERE emp_name LIKE 'A%';       -- Starts with 'A'

SELECT emp_name FROM employees
WHERE emp_name LIKE '_a%';      -- Second letter is 'a'

-- IS NULL / IS NOT NULL (never use = NULL)
SELECT emp_name FROM employees
WHERE manager_id IS NULL;
```

> [!warning] `NULL` Comparisons
> In SQL, `NULL` represents an unknown value. Any comparison like `manager_id = NULL` or `manager_id != NULL` evaluates to `UNKNOWN` (not `TRUE`). Always use `IS NULL` or `IS NOT NULL`.

---

## 4. `ORDER BY`

Sorts the final result set by one or more columns in ascending (`ASC`, default) or descending (`DESC`) order.

```sql
-- Sort by department A-Z, then by highest salary first within each department
SELECT emp_name, department, salary
FROM employees
ORDER BY department ASC, salary DESC;
```

---

## 5. Aggregate Functions

Aggregate functions perform a calculation across a set of rows and return a **single summary value**.

| Function | Purpose | Ignores `NULL`? |
| :--- | :--- | :--- |
| `COUNT(*)` | Counts total number of rows | No (counts all rows) |
| `COUNT(col)` | Counts non-`NULL` values in `col` | Yes |
| `SUM(col)` | Returns the sum of numeric values | Yes |
| `AVG(col)` | Returns the arithmetic mean | Yes |
| `MIN(col)` | Returns the smallest value | Yes |
| `MAX(col)` | Returns the largest value | Yes |

```sql
SELECT 
    COUNT(*) AS total_employees,
    COUNT(DISTINCT department) AS total_departments,
    AVG(salary) AS avg_salary,
    MIN(salary) AS min_salary,
    MAX(salary) AS max_salary
FROM employees;
```

---

## 6. `GROUP BY`

`GROUP BY` divides rows into summary groups based on one or more columns so that aggregate functions can be applied to **each group independently**.

```sql
-- Average salary and headcount per department
SELECT 
    department,
    COUNT(*) AS emp_count,
    AVG(salary) AS avg_salary
FROM employees
GROUP BY department;
```

> [!warning] The `GROUP BY` Rule
> Every column in the `SELECT` list that is **not** inside an aggregate function **must** appear in the `GROUP BY` clause *(SQL:1999+ exception: a column is also allowed if it is **functionally dependent** on the `GROUP BY` key—e.g., grouping by Primary Key `emp_id` lets you select `emp_name`)*.

---

## 7. `HAVING`

`HAVING` filters **groups** after `GROUP BY` and aggregate functions have been computed.

```sql
-- Departments with more than 5 employees and an average salary above 60,000
SELECT 
    department,
    COUNT(*) AS emp_count,
    AVG(salary) AS avg_salary
FROM employees
WHERE status = 'Active'          -- 1. Filter rows BEFORE grouping
GROUP BY department              -- 2. Form groups
HAVING COUNT(*) > 5              -- 3. Filter groups AFTER aggregation
   AND AVG(salary) > 60000
ORDER BY avg_salary DESC;        -- 4. Sort final output
```

### `WHERE` vs `HAVING`
| Feature | `WHERE` | `HAVING` |
| :--- | :--- | :--- |
| **Filters** | Individual rows | Aggregated groups |
| **Execution Timing** | Before `GROUP BY` | After `GROUP BY` |
| **Aggregate Functions** | Not allowed (`WHERE AVG(salary) > 5000` fails) | Allowed (`HAVING AVG(salary) > 5000` works) |
| **Used With** | `SELECT`, `UPDATE`, `DELETE` | `SELECT` (almost always with `GROUP BY`) |

---

## 8. SQL Logical Execution Order

Although you write a query starting with `SELECT`, the database engine evaluates clauses in this logical order:

1. `FROM` (and `JOIN`s) — identifies the source table(s)
2. `WHERE` — filters individual rows
3. `GROUP BY` — groups the remaining rows
4. `HAVING` — filters the groups
5. `SELECT` — evaluates expressions, aggregates, and column aliases
6. `DISTINCT` — removes duplicate rows
7. `ORDER BY` — sorts the result set
8. `LIMIT` / `OFFSET` — restricts the number of returned rows

> [!info] Why This Matters
> Because `SELECT` runs **after** `WHERE`, you cannot reference a `SELECT` column alias inside a `WHERE` clause—but you *can* reference it inside `ORDER BY`.

---
  
## Navigation
- Previous: [[01 - SQL Basics, DDL, Constraints & DML]]
- Next: [[03 - Joins & Set Operations]]

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[02 - Relational Constraints & NULLs]] — 3-valued logic and aggregate NULL behavior
- [[01 - Functional Dependencies & Keys]] — Functional dependency exception in GROUP BY
- [[05 - CTEs & Window Functions]] — Analytical aggregates without collapsing rows
- [[03 - Practical Index Design]] — How WHERE and ORDER BY clauses leverage indexes
<!-- DBMS-LINKS-END -->
