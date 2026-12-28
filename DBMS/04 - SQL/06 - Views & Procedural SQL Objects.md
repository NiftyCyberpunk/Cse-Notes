# Views & Procedural SQL Objects

## 1. Views

A **View** is a **virtual table** based on the result set of a stored `SELECT` query. It does not store data physically; every time you query a view, the database engine runs the underlying `SELECT` statement against the base tables.

### Syntax
```sql
-- Create or update a view
CREATE OR REPLACE VIEW active_engineering_emps AS
SELECT emp_id, emp_name, salary
FROM employees
WHERE department = 'Engineering' AND status = 'Active';

-- Query the view just like a regular table
SELECT * FROM active_engineering_emps
WHERE salary > 80000;

-- Remove a view
DROP VIEW IF EXISTS active_engineering_emps;
```

### Why Use Views?
* **Security & Access Control:** Expose only specific columns/rows to users (e.g., hiding `salary` or `ssn` columns).
* **Simplicity:** Encapsulate complex joins, aggregations, or filters behind a clean table-like interface.
* **Logical Data Independence:** If the underlying table schema changes, you can update the view definition without breaking applications that query it.

> [!info] Updatable Views
> Simple views (referencing a single table without `GROUP BY`, `DISTINCT`, or aggregates) can often be updated via `INSERT`, `UPDATE`, or `DELETE`, which modifies the underlying base table. Adding `WITH CHECK OPTION` ensures that any inserted or updated rows still satisfy the view's `WHERE` condition.

---

## 2. Materialized Views

A **Materialized View** stores the **actual physical result set** of a query on disk. Instead of re-running an expensive query every time it is accessed, the database reads the precomputed data directly.

```sql
-- PostgreSQL / Oracle syntax
CREATE MATERIALIZED VIEW mv_monthly_sales AS
SELECT 
    DATE_TRUNC('month', order_date) AS sales_month,
    SUM(amount) AS total_revenue
FROM orders
GROUP BY DATE_TRUNC('month', order_date);

-- Manually refresh the stored data when base tables change
REFRESH MATERIALIZED VIEW mv_monthly_sales;
```

> [!warning] Staleness Trade-off
> Materialized views offer much faster read performance for heavy analytical queries, but the data can become **stale** until refreshed. (Note: MySQL does not natively support materialized views; they are typically emulated using summary tables + scheduled events or triggers.)

### Views vs. Materialized Views
| Feature | Regular View | Materialized View |
| :--- | :--- | :--- |
| **Storage** | Virtual (stores only the SQL query) | Physical (stores query results on disk) |
| **Data Freshness** | Always real-time / up to date | Can be stale until refreshed |
| **Read Performance** | Re-executes query on every read | Very fast (reads precomputed data) |
| **Indexing** | Generally cannot be indexed directly | Can be indexed like a normal table |
| **Best For** | Security, simplifying queries | Dashboards, heavy reporting/OLAP |

---

## 3. Stored Procedures

A **Stored Procedure** is a named, precompiled block of SQL (and procedural logic like `IF/ELSE`, loops, and error handling) saved in the database and executed on demand using `CALL` (or `EXEC` in SQL Server).

### Parameters
* `IN` (default): Passes a value *into* the procedure.
* `OUT`: Returns a value *out of* the procedure to the caller.
* `INOUT`: Passes a value in and can modify it before returning it.

```sql
-- MySQL example: Give a percentage raise to a department
DELIMITER //

CREATE PROCEDURE give_dept_raise(
    IN p_dept_id INT,
    IN p_percent DECIMAL(5, 2),
    OUT p_updated_count INT
)
BEGIN
    UPDATE employees
    SET salary = salary * (1 + p_percent / 100)
    WHERE dept_id = p_dept_id;

    SET p_updated_count = ROW_COUNT();
END //

DELIMITER ;

-- Executing the stored procedure
CALL give_dept_raise(101, 10.00, @affected);
SELECT @affected AS employees_updated;
```

---

## 4. Functions (User-Defined Functions / UDFs)

A **Function** is a stored routine that accepts input parameters, performs a calculation, and **must return a value** (scalar value or, in some RDBMS, a table). Unlike stored procedures, functions can be called directly inside `SELECT`, `WHERE`, and `HAVING` clauses.

```sql
-- MySQL example: Calculate annual bonus
DELIMITER //

CREATE FUNCTION calc_bonus(p_salary DECIMAL(10, 2))
RETURNS DECIMAL(10, 2)
DETERMINISTIC
BEGIN
    DECLARE v_bonus DECIMAL(10, 2);
    IF p_salary >= 100000 THEN
        SET v_bonus = p_salary * 0.15;
    ELSE
        SET v_bonus = p_salary * 0.10;
    END IF;
    RETURN v_bonus;
END //

DELIMITER ;

-- Calling the function inside a SELECT statement
SELECT emp_name, salary, calc_bonus(salary) AS bonus
FROM employees;
```

### Stored Procedures vs. Functions
| Feature | Stored Procedure | Function |
| :--- | :--- | :--- |
| **Return Value** | Optional (0, 1, or multiple via `OUT` params) | Mandatory (must return a value via `RETURN`) |
| **How It's Called** | Standalone via `CALL` / `EXEC` | Inline inside `SELECT`, `WHERE`, expressions |
| **DML (`INSERT`/`UPDATE`/`DELETE`)** | Allowed | Generally restricted / discouraged |
| **Transactions (`COMMIT`/`ROLLBACK`)** | Allowed | Not allowed |
| **Parameters** | `IN`, `OUT`, `INOUT` | `IN` only (in most RDBMS) |

---

## 5. Triggers

A **Trigger** is a special procedural block that **automatically fires** in response to a specific DML event (`INSERT`, `UPDATE`, or `DELETE`) on a table.

### Trigger Timing & Row References
* **Timing:** `BEFORE` (validate/modify data before it is written) or `AFTER` (log changes, update audit tables).
* **Row References:**
  * `NEW.col`: The new value being inserted or updated (`INSERT`, `UPDATE`).
  * `OLD.col`: The existing value before an update or deletion (`UPDATE`, `DELETE`).

```sql
-- MySQL example: Automatically log salary changes to an audit table
DELIMITER //

CREATE TRIGGER trg_salary_audit
AFTER UPDATE ON employees
FOR EACH ROW
BEGIN
    IF OLD.salary <> NEW.salary THEN
        INSERT INTO salary_audit_log (emp_id, old_salary, new_salary, changed_at)
        VALUES (OLD.emp_id, OLD.salary, NEW.salary, NOW());
    END IF;
END //

DELIMITER ;
```

> [!warning] Use Triggers Sparingly
> Triggers execute silently behind the scenes. Overusing them can make debugging difficult, hurt write performance, and risk accidental **cascading or recursive trigger loops**.

---

## 6. Cursors

A **Cursor** is a database object used inside stored procedures or scripts to iterate through a query's result set **one row at a time** (row-by-row processing instead of set-based processing).

### Cursor Lifecycle
1. **`DECLARE`:** Define the cursor and associate it with a `SELECT` statement.
2. **`OPEN`:** Execute the `SELECT` query and populate the result set.
3. **`FETCH`:** Retrieve the next row into local variables (typically inside a loop).
4. **`CLOSE`:** Release the result set and free memory.

```sql
-- MySQL example: Loop through employees using a cursor
DELIMITER //

CREATE PROCEDURE process_high_earners()
BEGIN
    DECLARE v_done INT DEFAULT FALSE;
    DECLARE v_emp_name VARCHAR(100);
    DECLARE v_salary DECIMAL(10, 2);

    -- 1. Declare cursor
    DECLARE emp_cursor CURSOR FOR
        SELECT emp_name, salary FROM employees WHERE salary > 100000;

    -- Handler to stop the loop when no more rows are found
    DECLARE CONTINUE HANDLER FOR NOT FOUND SET v_done = TRUE;

    -- 2. Open cursor
    OPEN emp_cursor;

    read_loop: LOOP
        -- 3. Fetch next row
        FETCH emp_cursor INTO v_emp_name, v_salary;
        IF v_done THEN
            LEAVE read_loop;
        END IF;

        -- Perform row-level logic here (e.g., logging or calling another procedure)
        INSERT INTO executive_review (emp_name, salary) VALUES (v_emp_name, v_salary);
    END LOOP;

    -- 4. Close cursor
    CLOSE emp_cursor;
END //

DELIMITER ;
```

> [!tip] Prefer Set-Based SQL Over Cursors
> SQL engines are heavily optimized for **set-based operations** (`UPDATE`, `INSERT ... SELECT`, Window Functions). Cursors are significantly slower and consume more memory—only use them when row-by-row procedural logic is strictly unavoidable.

---
## Navigation
* Previous: [[05 - CTEs & Window Functions]]
* Next: [[07 - Prepared Statements & SQL Transactions]]

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[03 - Database System Structure and Architecture]] — External schema views & logical data independence
- [[01 - Access Control & Auditing]] — Using views for column/row-level security
- [[04 - Higher Normal Forms & Denormalization]] — Materialized views as controlled denormalization
<!-- DBMS-LINKS-END -->
