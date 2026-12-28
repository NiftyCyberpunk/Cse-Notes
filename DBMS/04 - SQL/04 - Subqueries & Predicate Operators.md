# Subqueries & Predicate Operators

## 1. Introduction to Subqueries

A **Subquery** (or inner query) is a `SELECT` statement nested inside another SQL statement (`SELECT`, `INSERT`, `UPDATE`, or `DELETE`). The inner query executes first (in non-correlated subqueries) and passes its result to the outer query.

### Types of Subqueries (by Return Shape)

#### 1. Scalar Subquery
Returns a **single value** (1 row, 1 column). Can be used wherever a single expression is expected (e.g., `=`, `>`, `<`, or inside `SELECT`).

```sql
-- Employees earning more than the company-wide average salary
SELECT emp_name, salary
FROM employees
WHERE salary > (
    SELECT AVG(salary) FROM employees
);
```

#### 2. Multi-Row Subquery
Returns **multiple rows** (1 column). Must be used with multi-row operators like `IN`, `NOT IN`, `ANY`, or `ALL`.

```sql
-- Employees working in departments located in 'New York'
SELECT emp_name, dept_id
FROM employees
WHERE dept_id IN (
    SELECT dept_id
    FROM departments
    WHERE location = 'New York'
);
```

#### 3. Table Subquery (Derived Table)
Returns a **temporary table** (multiple rows and columns) used inside the `FROM` clause. Must be given an alias.

```sql
-- Average of department-level maximum salaries
SELECT AVG(max_sal) AS avg_of_dept_max
FROM (
    SELECT dept_id, MAX(salary) AS max_sal
    FROM employees
    GROUP BY dept_id
) AS dept_max_salaries;
```

---

## 2. Correlated Subqueries

A **Correlated Subquery** is a subquery that references one or more columns from the **outer query**. Because it depends on the outer query's current row, it cannot be executed independently—it is logically re-evaluated **once for every row** processed by the outer query.

```sql
-- Employees earning more than the average salary of THEIR OWN department
SELECT e.emp_name, e.dept_id, e.salary
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.dept_id = e.dept_id   -- References outer table 'e'
);
```

### Non-Correlated vs. Correlated Subqueries
| Feature | Non-Correlated Subquery | Correlated Subquery |
| :--- | :--- | :--- |
| **Dependency** | Independent of outer query | References outer query columns |
| **Execution** | Runs **once** before the outer query | Logically runs **once per outer row** |
| **Performance** | Generally faster | Can be slower on large tables if not indexed or rewritten as a `JOIN` |

> [!tip] Correlated Subquery vs. `JOIN`
> Many correlated subqueries can be rewritten using a `JOIN` (or a Window Function / CTE), which often gives the query optimizer more flexibility and better performance on large datasets.

---

## 3. `EXISTS` and `NOT EXISTS`

`EXISTS` tests whether a subquery returns **at least one row**. It returns a boolean (`TRUE` or `FALSE`) and **short-circuits** as soon as the first matching row is found.

```sql
-- Departments that have at least one employee
SELECT d.dept_name
FROM departments d
WHERE EXISTS (
    SELECT 1
    FROM employees e
    WHERE e.dept_id = d.dept_id
);

-- Departments with NO employees
SELECT d.dept_name
FROM departments d
WHERE NOT EXISTS (
    SELECT 1
    FROM employees e
    WHERE e.dept_id = d.dept_id
);
```

> [!info] Why `SELECT 1`?
> Because `EXISTS` only checks whether a row exists (not what values it contains), writing `SELECT 1` is a standard convention that makes the intent clear.

### `IN` vs. `EXISTS` (and the `NULL` Trap)
* **`IN`** evaluates the entire subquery result set and compares values.
* **`NOT IN` Trap:** If the subquery inside `NOT IN` returns **even a single `NULL`**, the entire `NOT IN` condition evaluates to `UNKNOWN` and returns **0 rows**.
* **`NOT EXISTS`** handles `NULL`s safely and is almost always preferred over `NOT IN` when nullable columns are involved.

---

## 4. `ANY` and `ALL`

`ANY` (synonym: `SOME`) and `ALL` compare a single value against a set of values returned by a multi-row subquery. They must be preceded by a comparison operator (`=`, `!=`, `<`, `>`, `<=`, `>=`).

### `ANY`
Returns `TRUE` if the comparison is true for **at least one** value in the subquery result.

```sql
-- Employees earning more than AT LEAST ONE employee in Department 10
-- (Equivalent to: salary > MIN(salary) of Dept 10)
SELECT emp_name, salary
FROM employees
WHERE salary > ANY (
    SELECT salary
    FROM employees
    WHERE dept_id = 10
);
```

### `ALL`
Returns `TRUE` if the comparison is true for **every** value in the subquery result.

```sql
-- Employees earning more than EVERY employee in Department 10
-- (Equivalent to: salary > MAX(salary) of Dept 10)
SELECT emp_name, salary
FROM employees
WHERE salary > ALL (
    SELECT salary
    FROM employees
    WHERE dept_id = 10
);
```

### Quick Cheat Sheet: `ANY` and `ALL`
| Expression | Equivalent Meaning |
| :--- | :--- |
| `x = ANY (...)` | Same as `x IN (...)` |
| `x > ANY (...)` | Greater than the **minimum** value |
| `x < ANY (...)` | Less than the **maximum** value |
| `x > ALL (...)` | Greater than the **maximum** value |
| `x < ALL (...)` | Less than the **minimum** value |
| `x != ALL (...)` | Same as `x NOT IN (...)` |

> [!warning] Empty-Subquery Trap
> If the inner subquery returns **0 rows**, `x > ALL (empty)` evaluates to **`TRUE`** (vacuous truth—there is no counterexample), while `x > ANY (empty)` evaluates to **`FALSE`**.

---
## Navigation
- Previous: [[03 - Joins & Set Operations]]
- Next: [[05 - CTEs & Window Functions]]

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[02 - Relational Constraints & NULLs]] — Why NOT IN fails on NULL values (3VL)
- [[04 - Relational Calculus]] — Existential quantifiers behind EXISTS / NOT EXISTS
- [[02 - Logical Optimization & Query Rewriting]] — How optimizers unnest/flatten subqueries into semi-joins
<!-- DBMS-LINKS-END -->
