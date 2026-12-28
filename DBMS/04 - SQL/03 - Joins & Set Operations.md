# Joins & Set Operations

## 1. Introduction to Joins

A **JOIN** combines rows from two or more tables **horizontally** based on a related column between them (typically a Foreign Key referencing a Primary Key).

For the examples below, assume two tables:
* `employees (emp_id, emp_name, dept_id, manager_id)`
* `departments (dept_id, dept_name)`

---

## 2. Types of Joins

### 1. `INNER JOIN`
Returns **only the matching rows** where the join condition is satisfied in both tables. Unmatched rows from either table are excluded.

```sql
SELECT e.emp_name, d.dept_name
FROM employees e
INNER JOIN departments d
    ON e.dept_id = d.dept_id;
```

### 2. `LEFT JOIN` (or `LEFT OUTER JOIN`)
Returns **all rows from the left table** (`employees`) and the matching rows from the right table (`departments`). If there is no match, columns from the right table are filled with `NULL`.

```sql
SELECT e.emp_name, d.dept_name
FROM employees e
LEFT JOIN departments d
    ON e.dept_id = d.dept_id;
```

> [!tip] Finding Unmatched Rows (Left Anti-Join)
> Adding `WHERE d.dept_id IS NULL` to a `LEFT JOIN` returns only employees who are **not** assigned to any department.

### 3. `RIGHT JOIN` (or `RIGHT OUTER JOIN`)
Returns **all rows from the right table** (`departments`) and the matching rows from the left table (`employees`). Unmatched rows from the left table have `NULL` values.

```sql
SELECT e.emp_name, d.dept_name
FROM employees e
RIGHT JOIN departments d
    ON e.dept_id = d.dept_id;
```

### 4. `FULL OUTER JOIN`
Returns **all rows from both tables**. Where a match exists, the rows are combined; where no match exists, the missing side is filled with `NULL`.

```sql
-- Standard SQL (PostgreSQL, SQL Server, Oracle)
SELECT e.emp_name, d.dept_name
FROM employees e
FULL OUTER JOIN departments d
    ON e.dept_id = d.dept_id;
```

> [!info] Implementing `FULL OUTER JOIN` in MySQL
> MySQL does **not** natively support `FULL OUTER JOIN`. Emulate it with `LEFT JOIN` + **`UNION ALL`** + a filtered `RIGHT JOIN` (`WHERE e.dept_id IS NULL`)—avoid plain `UNION`, which silently drops legitimate duplicate rows (e.g., two employees with the same `emp_name` in the same department):
> ```sql
> SELECT e.emp_name, d.dept_name
> FROM employees e
> LEFT JOIN departments d ON e.dept_id = d.dept_id
> UNION ALL
> SELECT e.emp_name, d.dept_name
> FROM employees e
> RIGHT JOIN departments d ON e.dept_id = d.dept_id
> WHERE e.dept_id IS NULL;
> ```

### 5. `CROSS JOIN`
Produces the **Cartesian product** of both tables—every row from the first table is paired with every row from the second table. If Table A has $m$ rows and Table B has $n$ rows, the result has $m \times n$ rows.

```sql
-- Generates every possible (size, color) product combination
SELECT s.size_name, c.color_name
FROM sizes s
CROSS JOIN colors c;
```

> [!warning] Caution with `CROSS JOIN`
> `CROSS JOIN` does not use an `ON` clause. Avoid running it on large tables unless you intentionally need all combinations, as the output grows multiplicatively.

### 6. `SELF JOIN`
A `SELF JOIN` is a regular join (`INNER` or `LEFT`) where a table is joined **with itself**. It is useful for hierarchical data (such as employees and their managers) or comparing rows within the same table.

```sql
-- List each employee alongside their manager's name
SELECT 
    e.emp_name AS employee,
    m.emp_name AS manager
FROM employees e
LEFT JOIN employees m
    ON e.manager_id = m.emp_id;
```

---

## Quick Comparison: Join Types

| Join Type | Returns | Unmatched Left Rows | Unmatched Right Rows |
| :--- | :--- | :--- | :--- |
| `INNER JOIN` | Only matching rows | Excluded | Excluded |
| `LEFT JOIN` | All left + matching right | Included (`NULL` on right) | Excluded |
| `RIGHT JOIN` | All right + matching left | Excluded | Included (`NULL` on left) |
| `FULL OUTER JOIN` | All rows from both tables | Included (`NULL` on right) | Included (`NULL` on left) |
| `CROSS JOIN` | Every combination ($m \times n$) | N/A | N/A |
| `SELF JOIN` | Table joined with itself | Depends on `INNER`/`LEFT` | Depends on `INNER`/`LEFT` |

---

## 3. Set Operations

**Set Operations** combine the results of two or more `SELECT` queries **vertically** (stacking rows on top of each other).

> [!important] Rules for Set Operations (Union Compatibility)
> 1. Every `SELECT` statement must have the **same number of columns**.
> 2. Corresponding columns must have **compatible data types**.
> 3. Column names in the final output are taken from the **first `SELECT`** statement.
> 4. `ORDER BY` is placed only at the very end of the combined query.

### 1. `UNION`
Combines rows from both queries and **removes duplicate rows**.

```sql
SELECT city FROM customers
UNION
SELECT city FROM suppliers
ORDER BY city;
```

### 2. `UNION ALL`
Combines rows from both queries and **keeps all duplicates**. It is faster than `UNION` because the database does not perform a deduplication/sorting step.

```sql
SELECT city FROM customers
UNION ALL
SELECT city FROM suppliers;
```

### 3. `INTERSECT`
Returns **only the rows that appear in both** result sets (duplicates removed).

```sql
-- Cities where we have both customers and suppliers
SELECT city FROM customers
INTERSECT
SELECT city FROM suppliers;
```

### 4. `EXCEPT` (or `MINUS` in Oracle)
Returns rows from the **first query that do not appear in the second query**. *(Note: MySQL added native support for `INTERSECT` and `EXCEPT` starting in **MySQL 8.0.31**.)*

```sql
-- Cities where we have customers, but no suppliers
SELECT city FROM customers
EXCEPT
SELECT city FROM suppliers;
```

---

## Quick Comparison: Joins vs. Set Operations

| Feature | Joins | Set Operations |
| :--- | :--- | :--- |
| **Direction** | Combines data **horizontally** (adds columns) | Combines data **vertically** (adds rows) |
| **Requirement** | Related column(s) for the `ON` condition | Same number of columns & compatible types |
| **Typical Use** | Merging normalized tables (e.g., `orders` + `customers`) | Combining or comparing similar result sets |

---
## Navigation
* Previous: [[02 - Querying, Filtering & Aggregation]]
* Next: [[04 - Subqueries & Predicate Operators]]

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[03 - Relational Algebra]] — Formal definitions of joins, union, intersection & difference
- [[04 - Physical Execution, Join Algorithms & Performance Tuning]] — How DBMS executes joins (NLJ, Hash, Sort-Merge)
<!-- DBMS-LINKS-END -->
