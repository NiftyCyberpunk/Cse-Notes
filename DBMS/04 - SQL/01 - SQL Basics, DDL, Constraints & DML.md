# SQL Basics, DDL, Constraints & DML

## 1. Introduction to SQL

**SQL (Structured Query Language)** is the standard domain-specific language used to communicate with and manage Relational Database Management Systems (RDBMS) such as MySQL, PostgreSQL, Oracle, and SQL Server.

> [!info] Declarative Nature
> SQL is a **declarative** language—you specify *what* data you want or *what* structure you need, and the database engine's query optimizer decides *how* to execute it.

### SQL Sublanguages
SQL commands are grouped into five main categories:

| Sublanguage | Full Name | Purpose | Common Commands |
| :--- | :--- | :--- | :--- |
| **DDL** | Data Definition Language | Defines and modifies database schema/structure | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` |
| **DML** | Data Manipulation Language | Inserts, updates, and deletes data inside tables | `INSERT`, `UPDATE`, `DELETE` |
| **DQL** | Data Query Language | Retrieves data from the database | `SELECT` |
| **DCL** | Data Control Language | Controls access and permissions | `GRANT`, `REVOKE` |
| **TCL** | Transaction Control Language | Manages transactions and data integrity | `COMMIT`, `ROLLBACK`, `SAVEPOINT` |

### Common SQL Data Types
* **Numeric:** `INT` (or `INTEGER`), `BIGINT`, `DECIMAL(p, s)` / `NUMERIC(p, s)` (exact precision, ideal for money), `FLOAT` / `DOUBLE`.
* **String / Character:** `CHAR(n)` (fixed-length), `VARCHAR(n)` (variable-length), `TEXT` (large text).
* **Date & Time:** `DATE` (`YYYY-MM-DD`), `TIME` (`HH:MM:SS`), `DATETIME` / `TIMESTAMP`.
* **Boolean:** `BOOLEAN` (stored as `TRUE`/`FALSE` or `1`/`0`).

---

## 2. Creating and Managing Databases

Before creating tables, you need a database (schema) to hold them.

```sql
-- Create a new database
CREATE DATABASE university_db;

-- Create only if it doesn't already exist (prevents errors)
CREATE DATABASE IF NOT EXISTS university_db;

-- List all databases (MySQL)
SHOW DATABASES;

-- Select a database to work with
USE university_db;

-- Permanently delete a database and all its tables
DROP DATABASE IF EXISTS university_db;
```

> [!warning] Caution with `DROP DATABASE`
> `DROP DATABASE` is irreversible and immediately removes all tables, views, and data inside the database.

---

## 3. DDL: `CREATE`, `ALTER`, `DROP`, `TRUNCATE`

DDL commands operate on the **structure (schema)** of database objects. In most RDBMS (like MySQL and Oracle), DDL commands are **auto-committed** and cannot be rolled back.

### `CREATE TABLE`
Defines a new table, its columns, data types, and constraints.

```sql
CREATE TABLE students (
    student_id INT,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    email VARCHAR(100),
    enrollment_date DATE
);
```

### `ALTER TABLE`
Modifies the structure of an existing table without deleting its data.

```sql
-- Add a new column
ALTER TABLE students
ADD COLUMN phone VARCHAR(15);

-- Modify a column's data type or size (MySQL syntax)
ALTER TABLE students
MODIFY COLUMN phone VARCHAR(20);
-- Note: PostgreSQL uses: ALTER COLUMN phone TYPE VARCHAR(20);

-- Rename a column
ALTER TABLE students
RENAME COLUMN phone TO contact_number;

-- Drop a column
ALTER TABLE students
DROP COLUMN contact_number;

-- Rename the table itself
ALTER TABLE students
RENAME TO university_students;
```

### `DROP TABLE`
Completely removes the table definition, all its rows, indexes, and constraints from the database.

```sql
DROP TABLE IF EXISTS university_students;
```

### `TRUNCATE TABLE`
Removes **all rows** from a table while keeping the table structure intact. It is much faster than `DELETE` because it deallocates data pages instead of logging each row deletion individually.

```sql
TRUNCATE TABLE students;
```

---

## 4. SQL Constraints

Constraints are rules enforced on table columns to ensure **data integrity**, accuracy, and reliability. They can be defined at the **column level** or the **table level**.

| Constraint    | Description                                                                                            |
| :------------ | :----------------------------------------------------------------------------------------------------- |
| `NOT NULL`    | Ensures a column cannot store a `NULL` value.                                                          |
| `UNIQUE`      | Ensures all values in a column (or group of columns) are distinct. (Allows `NULL`s in most RDBMS).     |
| `PRIMARY KEY` | Uniquely identifies each row. Combines `NOT NULL` + `UNIQUE`.                                          |
| `FOREIGN KEY` | Links a column to a `PRIMARY KEY` (or `UNIQUE` key) in another table to enforce referential integrity. |
| `CHECK`       | Ensures all values in a column satisfy a specific boolean condition.                                   |
| `DEFAULT`     | Assigns a default value to a column when no value is specified during `INSERT`.                        |

### Example: Applying Constraints
```sql
CREATE TABLE employees (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    age INT CHECK (age >= 18),
    salary DECIMAL(10, 2) CHECK (salary > 0),
    status VARCHAR(20) DEFAULT 'Active'
);
```

> [!tip] Naming Constraints
> Naming constraints explicitly (e.g., `CONSTRAINT chk_age CHECK (age >= 18)`) makes it much easier to debug errors and drop/alter specific constraints later using `ALTER TABLE employees DROP CONSTRAINT chk_age;`.

---

## 5. Primary Key and Foreign Key

### Primary Key (PK)
* Uniquely identifies every record in a table.
* A table can have **only one** Primary Key.
* Cannot contain `NULL` values.
* **Composite Primary Key:** A primary key made up of two or more columns combined.

```sql
-- Composite Primary Key example
CREATE TABLE course_enrollments (
    student_id INT,
    course_id INT,
    enrolled_on DATE,
    PRIMARY KEY (student_id, course_id)
);
```

### Foreign Key (FK) & Referential Integrity
* A Foreign Key in a **child table** references the Primary Key (or a `UNIQUE` key) in a **parent table**.
* It prevents orphan records—you cannot insert a value in the child table that doesn't exist in the parent table.

```sql
CREATE TABLE departments (
    dept_id INT PRIMARY KEY,
    dept_name VARCHAR(50) NOT NULL
);

CREATE TABLE faculty (
    faculty_id INT PRIMARY KEY,
    faculty_name VARCHAR(100) NOT NULL,
    dept_id INT,
    CONSTRAINT fk_dept
        FOREIGN KEY (dept_id)
        REFERENCES departments(dept_id)
        ON DELETE SET NULL
        ON UPDATE CASCADE
);
```

### Referential Actions (`ON DELETE` / `ON UPDATE`)
These define what happens to child rows when a referenced parent row is deleted or updated:
* `RESTRICT` / `NO ACTION` (Default): Blocks the delete/update if matching child rows exist.
* `CASCADE`: Automatically deletes or updates the matching child rows.
* `SET NULL`: Sets the foreign key column in child rows to `NULL` (column must be nullable).
* `SET DEFAULT`: Sets the foreign key column to its default value.

---

## 6. DML: `INSERT`, `UPDATE`, `DELETE`

DML commands manipulate the **actual data (rows)** inside tables. Unlike DDL, DML changes can be rolled back if executed inside a transaction.

### `INSERT`
Adds new rows to a table.

```sql
-- 1. Insert specifying column names (Best Practice)
INSERT INTO departments (dept_id, dept_name)
VALUES (101, 'Computer Science');

-- 2. Insert multiple rows in a single statement
INSERT INTO departments (dept_id, dept_name)
VALUES 
    (102, 'Mathematics'),
    (103, 'Physics'),
    (104, 'Electrical Engineering');
```

### `UPDATE`
Modifies existing rows in a table.

```sql
-- Update specific row(s) using WHERE
UPDATE employees
SET salary = salary * 1.10, status = 'Promoted'
WHERE emp_id = 1001;
```

### `DELETE`
Removes specific rows from a table.

```sql
-- Delete specific row(s) using WHERE
DELETE FROM employees
WHERE status = 'Inactive';
```

> [!danger] Never Forget the `WHERE` Clause!
> Running `UPDATE employees SET salary = 0;` or `DELETE FROM employees;` **without a `WHERE` clause** will update or delete **every single row** in the table.

---

## Quick Comparison: `DELETE` vs `TRUNCATE` vs `DROP`

| Feature | `DELETE` | `TRUNCATE` | `DROP` |
| :--- | :--- | :--- | :--- |
| **Category** | DML | DDL | DDL |
| **Target** | Specific rows (with `WHERE`) or all rows | All rows only (no `WHERE` clause) | Entire table (data + structure) |
| **Table Structure** | Preserved | Preserved | Removed completely |
| **Speed** | Slower (logs each row) | Faster (deallocates pages) | Fastest |
| **Rollback** | Yes (inside a transaction) | No (auto-committed in most RDBMS*) | No* |
| **Auto-Increment** | Counter is **not** reset | Counter is **reset** to seed value | N/A |

*\*Note: PostgreSQL supports rolling back DDL commands like `TRUNCATE` and `DROP` inside a transaction block.*

---
## Next Chapter
* [[02 - Querying, Filtering & Aggregation]]

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[03 - Database System Structure and Architecture]] — Overview of DDL, DML, DQL, DCL & TCL
- [[02 - Relational Constraints & NULLs]] — Theory behind PK, FK, CHECK & referential actions
- [[04 - Keys in DBMS]] — Key hierarchy and composite keys
- [[08 - Mapping ER Diagrams to Relational Tables]] — Turning ER schemas into CREATE TABLE DDL
<!-- DBMS-LINKS-END -->
