# Prepared Statements & SQL Transactions

## 1. Prepared Statements

A **Prepared Statement** (also called a **parameterized query**) is a feature where an SQL query template is parsed, compiled, and optimized by the database engine **once**, and then executed one or more times with different parameter values.

### How Prepared Statements Work
1. **Prepare:** The database receives the SQL template with placeholders (e.g., `?` in MySQL or `$1` in PostgreSQL), checks syntax, and builds an execution plan.
2. **Bind & Execute:** The client sends only the parameter values, which are bound to the placeholders and executed using the precompiled plan.
3. **Deallocate:** The prepared statement is freed from memory when no longer needed.

### SQL Syntax (MySQL Example)
```sql
-- 1. Prepare the statement with '?' placeholders
PREPARE get_emps_by_dept FROM
    'SELECT emp_id, emp_name, salary FROM employees WHERE dept_id = ? AND salary > ?';

-- 2. Set parameter values and execute
SET @dept = 101;
SET @min_sal = 60000;
EXECUTE get_emps_by_dept USING @dept, @min_sal;

-- Reuse the same prepared plan with different values
SET @dept = 102;
SET @min_sal = 75000;
EXECUTE get_emps_by_dept USING @dept, @min_sal;

-- 3. Release resources
DEALLOCATE PREPARE get_emps_by_dept;
```

### Key Benefits
* **Prevents SQL Injection:** Because the SQL structure is compiled *before* user input is supplied, parameters are strictly treated as **data**, never as executable SQL code.
* **Performance (Plan Reuse):** When the same query runs repeatedly with different values, the database avoids re-parsing and re-optimizing the SQL string every time.
* **Reduced Network Overhead:** Only the parameter values are sent on subsequent executions.

> [!danger] Why String Concatenation Is Vulnerable (SQL Injection)
> If an application builds a query by concatenating strings:
> ```sql
> -- Vulnerable: user enters "' OR '1'='1"
> SELECT * FROM users WHERE username = '' OR '1'='1';
> ```
> With a prepared statement (`WHERE username = ?`), the input `' OR '1'='1` is searched literally as a username string, completely neutralizing the attack.

---

## 2. Transactions Using SQL

A **Transaction** is a single logical unit of work consisting of one or more SQL statements that must either **all succeed together** or **all fail together**.

For example, transferring ₹5,000 from Account A to Account B requires two `UPDATE` statements. If the system crashes after debiting Account A but before crediting Account B, the database would be left in an inconsistent state without a transaction.

### The ACID Properties
| Property | Meaning |
| :--- | :--- |
| **Atomicity** | "All or nothing" — either every operation in the transaction is applied, or none of them are. |
| **Consistency** | A transaction brings the database from one valid state to another, preserving all constraints and rules. |
| **Isolation** | Concurrent transactions execute without interfering with each other's intermediate states. |
| **Durability** | Once a transaction is committed, its changes are permanently saved—even if the system crashes immediately afterward. |

---

## 3. Transaction Control Language (TCL) Commands

| Command | Purpose |
| :--- | :--- |
| `START TRANSACTION` / `BEGIN` | Explicitly starts a new transaction block (temporarily disables auto-commit). |
| `COMMIT` | Permanently saves all changes made during the current transaction. |
| `ROLLBACK` | Undoes all changes made since the transaction started. |
| `SAVEPOINT <name>` | Sets a named checkpoint inside a transaction to allow partial rollbacks. |
| `ROLLBACK TO <name>` | Undoes changes only back to the specified savepoint (transaction remains active). |
| `RELEASE SAVEPOINT <name>` | Deletes a savepoint that is no longer needed. |

### Example: Bank Transfer Transaction
```sql
START TRANSACTION;

-- Step 1: Debit Account 101
UPDATE accounts
SET balance = balance - 5000
WHERE account_id = 101;

-- Step 2: Credit Account 202
UPDATE accounts
SET balance = balance + 5000
WHERE account_id = 202;

-- If both steps succeed without error, make changes permanent
COMMIT;

-- If any error occurs (e.g., insufficient balance), undo everything:
-- ROLLBACK;
```

### Example: Using `SAVEPOINT` for Partial Rollbacks
```sql
START TRANSACTION;

INSERT INTO orders (order_id, customer_id, total) VALUES (501, 12, 2500);
SAVEPOINT after_order;

INSERT INTO order_items (order_id, product_id, qty) VALUES (501, 99, 2);
-- Suppose product 99 is out of stock; roll back only the item insert:
ROLLBACK TO SAVEPOINT after_order;

-- Insert a substitute item instead
INSERT INTO order_items (order_id, product_id, qty) VALUES (501, 88, 2);

COMMIT;
```

> [!info] `AUTOCOMMIT` Mode
> By default in MySQL and PostgreSQL, **auto-commit is ON**, meaning every individual SQL statement is automatically wrapped in its own transaction and immediately committed. Running `START TRANSACTION` (or `SET autocommit = 0;`) lets you group multiple statements into a single atomic unit.

> [!warning] DDL and Implicit Commits
> In MySQL and Oracle, executing a DDL statement (`CREATE`, `ALTER`, `DROP`, `TRUNCATE`) inside an open transaction triggers an **implicit `COMMIT`**, permanently saving prior changes and ending the transaction.

---

## 4. Transaction Isolation Levels

Isolation levels control the trade-off between **data consistency** and **concurrency (performance)** when multiple transactions run at the same time.

### Concurrency Anomalies
* **Dirty Read:** Reading uncommitted data written by another transaction that might later roll back.
* **Non-Repeatable Read:** Re-reading the same row within a transaction and seeing different values because another transaction updated and committed it in between.
* **Phantom Read:** Re-running a range query (`WHERE ...`) and seeing new rows appear (or disappear) because another transaction inserted/deleted matching rows and committed.

### SQL Standard Isolation Levels
| Isolation Level                                | Dirty Read | Non-Repeatable Read | Phantom Read | Concurrency |
| :--------------------------------------------- | :--------: | :-----------------: | :----------: | :---------- |
| `READ UNCOMMITTED`                             |  Possible  |      Possible       |   Possible   | Highest     |
| `READ COMMITTED` *(PostgreSQL/Oracle default)* | Prevented  |      Possible       |   Possible   | High        |
| `REPEATABLE READ` *(MySQL InnoDB default)*     | Prevented  |      Prevented      |  Possible*   | Medium      |
| `SERIALIZABLE`                                 | Prevented  |      Prevented      |  Prevented   | Lowest      |

*\*Note: MySQL InnoDB's `REPEATABLE READ` uses MVCC and gap locking to prevent most phantom reads as well.*

### Setting Isolation Level in SQL
```sql
-- Set isolation level for the next transaction only
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

-- Set isolation level for the entire current session (MySQL)
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;

START TRANSACTION;
-- ... queries ...
COMMIT;
```

---
## Navigation
* Previous: [[06 - Views & Procedural SQL Objects]]

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[01 - Transaction Fundamentals & Schedules]] — Deep dive into ACID, states & schedules
- [[03 - Concurrency Problems & Isolation Levels]] — Deep dive into anomalies & isolation levels
- [[04 - Lock-Based Concurrency Control & Deadlocks]] — 2PL, gap & next-key locks behind isolation
- [[05 - Timestamp Ordering, Optimistic Control & MVCC]] — MVCC behind PostgreSQL & InnoDB isolation
- [[02 - Query Defense & Data Encryption]] — SQL injection attack vectors & parameterized defense
- [[01 - Database Architecture & Connection Management]] — Prepared statement caveats with transaction pooling
<!-- DBMS-LINKS-END -->
