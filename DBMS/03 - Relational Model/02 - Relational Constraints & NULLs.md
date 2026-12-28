# Relational Constraints & NULL Values 

**Relational constraints** (also known as *integrity constraints*) are rules enforced by a Database Management System (DBMS) to ensure the accuracy, validity, and consistency of data across tables. Whenever a modification operation (`INSERT`, `UPDATE`, or `DELETE`) is executed, the DBMS validates it against these constraints and rejects any change that causes a violation.

---

## 1. Relational Constraints

Integrity constraints act as guardrails for a relational database. They are broadly classified into two categories:

1. **Inherent (Implicit) Constraints:** Rules built directly into the Relational Model itself.
   * Every cell must contain an atomic (indivisible) value.
   * No two tuples in a relation can be completely identical.
2. **Schema-Based (Explicit) Constraints:** Rules explicitly defined by the database designer in the Data Definition Language (DDL), such as `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`, and `CHECK`.

> **Note:** There is also a third category called **Application-Based (Semantic) Constraints**—complex business rules that cannot be easily expressed in standard DDL (e.g., *"A student cannot enroll in more than 6 courses per semester"*) and are instead enforced using SQL **Triggers**, **Assertions**, or application-level code.

---

## 2. Entity Integrity Constraint

### The Rule
No attribute that is part of a relation's **Primary Key** can ever contain a `NULL` value.

### Why It Matters
A Primary Key is used to uniquely identify every tuple (row) in a relation. If a primary key value were `NULL`, it would be impossible to uniquely identify that tuple or reliably reference it from another table.

### Key Details
* **Single-Attribute Primary Key:** The column cannot be `NULL` and must be unique.
* **Composite Primary Key:** If a primary key consists of multiple attributes—for example, `ENROLLMENT(Roll_No, Course_ID, Grade)`—then **none** of the participating attributes (`Roll_No` or `Course_ID`) can be `NULL`.

### Example
```sql
CREATE TABLE STUDENT (
    Roll_No INT PRIMARY KEY,
    Name    VARCHAR(50) NOT NULL,
    Branch  VARCHAR(10)
);
```

* **Valid:** `INSERT INTO STUDENT VALUES (101, 'Aarav', 'CSE');`
* **Violation:** `INSERT INTO STUDENT VALUES (NULL, 'Priya', 'ECE');` $\rightarrow$ *Rejected by DBMS (Entity Integrity violation).*

---

## 3. Referential Integrity Constraint

### The Rule
A **Foreign Key** in a referencing (child) relation must either:
1. Match an existing Primary Key (or Candidate Key) value in the referenced (parent) relation, **or**
2. Be completely `NULL` (provided the foreign key column is not declared `NOT NULL`).

### Why It Matters
Referential integrity maintains consistency between related tables and prevents **dangling references** (orphaned records)—such as an enrollment record pointing to a student ID that does not exist.

### Example Schema
* **Parent (Referenced) Table:** `DEPARTMENT(Dept_ID, Dept_Name)`
* **Child (Referencing) Table:** `STUDENT(Roll_No, Name, Dept_ID)` where `Dept_ID` references `DEPARTMENT(Dept_ID)`.

```sql
CREATE TABLE DEPARTMENT (
    Dept_ID   VARCHAR(5) PRIMARY KEY,
    Dept_Name VARCHAR(50) NOT NULL
);

CREATE TABLE STUDENT (
    Roll_No INT PRIMARY KEY,
    Name    VARCHAR(50) NOT NULL,
    Dept_ID VARCHAR(5),
    FOREIGN KEY (Dept_ID) REFERENCES DEPARTMENT(Dept_ID)
        ON DELETE SET NULL
        ON UPDATE CASCADE
);
```

### Operations That Can Cause Violations

| Operation | Table | Potential Violation |
| :--- | :--- | :--- |
| **`INSERT`** | Child (`STUDENT`) | Inserting a `Dept_ID` (e.g., `'D99'`) that does not exist in `DEPARTMENT`. |
| **`UPDATE`** | Child (`STUDENT`) | Changing a student's `Dept_ID` to a value that does not exist in `DEPARTMENT`. |
| **`DELETE`** | Parent (`DEPARTMENT`) | Deleting a department (e.g., `'D1'`) while students in `STUDENT` still reference `'D1'`. |
| **`UPDATE`** | Parent (`DEPARTMENT`) | Changing a `Dept_ID` in `DEPARTMENT` while child rows still reference the old ID. |

### Referential Actions (`ON DELETE` / `ON UPDATE`)
When a parent key is deleted or updated, the DBMS can handle dependent child rows using one of four standard actions:

1. **`RESTRICT` / `NO ACTION`:** Rejects the `DELETE` or `UPDATE` on the parent table if matching child rows exist. *(Default in most RDBMSs).*
2. **`CASCADE`:** Automatically propagates the change—deleting matching child rows on `DELETE`, or updating the child foreign key on `UPDATE`.
3. **`SET NULL`:** Sets the foreign key column in matching child rows to `NULL` (requires the foreign key column to allow `NULL`).
4. **`SET DEFAULT`:** Resets the foreign key column in matching child rows to a predefined default value.

---

## 4. Domain Constraints

### The Rule
Every attribute value in a tuple must be an **atomic** value drawn strictly from the domain defined for that attribute.

### What Domain Constraints Enforce
* **Data Type:** Ensures values match the declared type (e.g., `INT`, `VARCHAR`, `DATE`, `DECIMAL`).
* **Length / Precision:** Restricts size (e.g., `VARCHAR(50)` or `DECIMAL(3,2)`).
* **Value Ranges & Conditions (`CHECK`):** Enforces logical bounds (e.g., `CGPA >= 0.0 AND CGPA <= 10.0`).
* **Allowed Sets (`CHECK IN` / `ENUM`):** Restricts values to a specific list (e.g., `Branch IN ('CSE', 'ECE', 'ME', 'CE')`).
* **Nullability (`NOT NULL`) & Defaults (`DEFAULT`):** Controls whether a value may be omitted.

### Example
```sql
CREATE TABLE STUDENT (
    Roll_No INT PRIMARY KEY,
    Name    VARCHAR(50) NOT NULL,
    Branch  VARCHAR(10) CHECK (Branch IN ('CSE', 'ECE', 'ME', 'CE')),
    CGPA    DECIMAL(3,2) CHECK (CGPA >= 0.0 AND CGPA <= 10.0)
);
```

* **Violation:** `INSERT INTO STUDENT VALUES (104, 'Rohan', 'BIO', 11.5);` $\rightarrow$ *Rejected because `'BIO'` is not in the allowed set and `11.5` exceeds the CGPA range.*

---

## 5. NULL Values

`NULL` is a special marker in SQL representing the **absence of a value**. It is **not** equivalent to `0`, an empty string `""`, or a whitespace character `" "`.

### Common Interpretations of `NULL`
1. **Value Unknown:** The value exists in reality, but is not currently known (e.g., a student's `Phone_No` has not been recorded yet).
2. **Value Not Applicable:** The attribute does not apply to this specific tuple (e.g., `Thesis_Topic` for a first-year undergraduate).
3. **Value Withheld:** The value exists and is applicable, but is hidden for privacy or security reasons.

### Three-Valued Logic (3VL)
Because `NULL` represents an unknown state, SQL extends standard Boolean logic (`TRUE`, `FALSE`) into **Three-Valued Logic** (`TRUE`, `FALSE`, `UNKNOWN`).

Any standard comparison (`=`, `!=`, `<`, `>`, `<=`, `>=`) involving `NULL` evaluates to **`UNKNOWN`**, not `TRUE` or `FALSE`.

| Expression | Result |
| :--- | :--- |
| `5 = NULL` | `UNKNOWN` |
| `NULL = NULL` | `UNKNOWN` |
| `NULL != NULL` | `UNKNOWN` |
| `NULL IS NULL` | `TRUE` |
| `NULL IS NOT NULL` | `FALSE` |

#### Truth Table for `AND`, `OR`, `NOT` with `UNKNOWN`

| $A$ | $B$ | $A \text{ AND } B$ | $A \text{ OR } B$ | $\text{NOT } A$ |
| :--- | :--- | :--- | :--- | :--- |
| `TRUE` | `UNKNOWN` | `UNKNOWN` | `TRUE` | `FALSE` |
| `FALSE` | `UNKNOWN` | `FALSE` | `UNKNOWN` | `TRUE` |
| `UNKNOWN` | `UNKNOWN` | `UNKNOWN` | `UNKNOWN` | `UNKNOWN` |

> **SQL Best Practice:** A `WHERE` clause only returns rows where the condition evaluates to `TRUE` (both `FALSE` and `UNKNOWN` are filtered out). Always use `IS NULL` or `IS NOT NULL` instead of `= NULL`.

### Behavior of `NULL` in Aggregate Functions
* `SUM()`, `AVG()`, `MIN()`, `MAX()`, and `COUNT(column_name)` **ignore `NULL` values**.
* **`COUNT(*)`** counts **all rows** in the table, including rows that contain `NULL` values.

---

## Quick Revision Summary

| Concept | Core Rule | Primary SQL Mechanism |
| :--- | :--- | :--- |
| **Entity Integrity** | Primary key attributes cannot be `NULL`. | `PRIMARY KEY` |
| **Referential Integrity** | Foreign key must match a parent key or be `NULL`. | `FOREIGN KEY ... REFERENCES` |
| **Domain Constraints** | Values must be atomic and within allowed type/range. | Data types, `CHECK`, `NOT NULL`, `DEFAULT` |
| **NULL Values** | Represents missing/unknown data; evaluated via 3VL. | `IS NULL`, `IS NOT NULL` |

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[04 - Keys in DBMS]] — Primary, candidate & foreign key definitions
- [[01 - SQL Basics, DDL, Constraints & DML]] — SQL constraint syntax and referential actions
- [[02 - Querying, Filtering & Aggregation]] — IS NULL and aggregate NULL handling in SQL
- [[04 - Subqueries & Predicate Operators]] — The NOT IN + NULL 3VL trap in subqueries
<!-- DBMS-LINKS-END -->
