# Keys in DBMS

In a relational database, **keys** are attributes (or sets of attributes) that are used to uniquely identify a tuple (row) in a relation (table). They also play a crucial role in establishing relationships between different tables and maintaining data integrity.

To understand the different types of keys, let's consider a sample `Students` table and an `Enrollments` table.

### Sample Table: `Students`
| Student_ID | Roll_No | Email | First_Name | Last_Name | Phone_Number |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 101 | CS01 | rahul@uni.edu | Rahul | Sharma | 9876543210 |
| 102 | CS02 | priya@uni.edu | Priya | Patel | 9123456780 |
| 103 | EC01 | amit@uni.edu | Amit | Verma | 9988776655 |

---

## 1. Super Key

A **Super Key** is a set of one or more attributes that can uniquely identify a row in a table. It is the broadest category of keys. If a key uniquely identifies rows, adding *any* other attribute to it will still result in a valid Super Key.

*   **Key Property:** Contains a unique identifier, plus zero or more extra (possibly redundant) attributes.
*   **Examples from `Students` table:**
    *   `{Student_ID}`
    *   `{Email}`
    *   `{Roll_No}`
    *   `{Student_ID, First_Name}` (Redundant, since `Student_ID` alone is unique)
    *   `{Email, Phone_Number, Last_Name}`
    *   `{Student_ID, Roll_No, Email, First_Name, Last_Name, Phone_Number}` (The entire row)

> **Note:** Every table has at least one super key (the combination of all its columns, assuming no duplicate rows exist).

---

## 2. Candidate Key

A **Candidate Key** is a **minimal Super Key**. This means it is a Super Key with no redundant attributes—if you remove any attribute from a Candidate Key, it loses its ability to uniquely identify a row.

*   **Key Properties:**
    *   Must be unique for every row.
    *   Cannot contain `NULL` values in strict relational theory. *(In SQL, `UNIQUE` enforces candidate-key uniqueness: the SQL standard, MySQL, and PostgreSQL allow **multiple** `NULL`s because `NULL != NULL` under 3VL; SQL Server allows only one `NULL` by default.)*
    *   Minimal (cannot be reduced further).
*   **Examples from `Students` table:**
    *   `{Student_ID}`
    *   `{Roll_No}`
    *   `{Email}`
    *   `{Phone_Number}` (assuming every student has a unique phone number)

*Why isn't `{Student_ID, First_Name}` a Candidate Key?* Because if you remove `First_Name`, `{Student_ID}` still uniquely identifies the row. Therefore, it is not minimal.

---

## 3. Primary Key

A **Primary Key** is the specific Candidate Key chosen by the database designer to be the main unique identifier for the table.

*   **Key Properties:**
    *   **Uniqueness:** Every row must have a distinct value.
    *   **NOT NULL:** A Primary Key can never contain `NULL` values.
    *   **Limit:** A table can have **only one** Primary Key (though that key can consist of multiple columns—see Composite Key below).
    *   **Immutability:** Ideally, its value should rarely or never change.
*   **Example from `Students` table:**
    *   Out of the Candidate Keys (`Student_ID`, `Roll_No`, `Email`, `Phone_Number`), the designer selects **`{Student_ID}`** as the Primary Key because it is short, numeric (fast for indexing), and unlikely to change.

---

## 4. Alternate Key

> [!note] Terminology Note
> Some textbooks also call an Alternate Key a *"Secondary Key"*, but in physical indexing (Unit 06), a **Secondary Key** means *any* non-primary search/index attribute (which does **not** need to be unique). Prefer **Alternate Key** to avoid confusion.

An **Alternate Key** is any Candidate Key that was **not** chosen to be the Primary Key. In other words, they are the "runners-up."

*   **Formula:** `Alternate Keys = Candidate Keys - Primary Key`
*   **Key Property:** Still uniquely identifies a row, and in SQL is usually enforced with a `UNIQUE` constraint.
*   **Examples from `Students` table:**
    *   Since `{Student_ID}` was chosen as the Primary Key, the remaining Candidate Keys become Alternate Keys:
        *   `{Roll_No}`
        *   `{Email}`
        *   `{Phone_Number}`

---

## 5. Foreign Key

A **Foreign Key** is an attribute (or set of attributes) in one table that refers to the **Primary Key** (or a `UNIQUE` key) of another table. It is used to link two tables together and enforce **Referential Integrity** (preventing orphaned records).

### Sample Table: `Enrollments`
| Enrollment_ID (PK) | Student_ID (FK) | Course_ID (FK) | Enrollment_Date |
| :--- | :--- | :--- | :--- |
| E01 | 101 | C10 | 2026-08-01 |
| E02 | 101 | C12 | 2026-08-02 |
| E03 | 102 | C10 | 2026-08-03 |

*   **Key Properties:**
    *   Can contain **duplicate values** (e.g., Student `101` is enrolled in multiple courses).
    *   Can contain **`NULL` values** (unless restricted by a `NOT NULL` constraint).
    *   A value inserted into the Foreign Key column must already exist in the referenced Parent Table's Primary Key column.
*   **Relationship:**
    *   In the `Enrollments` table, `Student_ID` is a **Foreign Key** that references `Student_ID` (Primary Key) in the `Students` table.

---

## 6. Composite Key

A **Composite Key** is a key (Primary, Candidate, or Foreign) that consists of **two or more attributes** used together to uniquely identify a row. Individual columns within a Composite Key are not unique on their own, but their combination is.

### Sample Table: `Course_Enrollments`
| Student_ID | Course_ID | Semester | Grade |
| :--- | :--- | :--- | :--- |
| 101 | CS101 | Fall 2026 | A |
| 101 | MA202 | Fall 2026 | B+ |
| 102 | CS101 | Fall 2026 | A- |

*   **Why is it needed here?**
    *   `Student_ID` alone is not unique (Student `101` appears twice).
    *   `Course_ID` alone is not unique (`CS101` appears twice).
    *   However, the combination **`{Student_ID, Course_ID}`** is unique because a student cannot enroll in the exact same course twice in this table.
*   Therefore, `{Student_ID, Course_ID}` acts as a **Composite Primary Key**.

---

## Visual Hierarchy

```text
Super Key
 └── Candidate Key (Minimal Super Key)
      ├── Primary Key (Selected Candidate Key)
      └── Alternate Key (Remaining Candidate Keys)
```

---

## Quick Comparison Table

| Key Type | Uniqueness Required? | Allows `NULL`? | Can have Multiple per Table? | Primary Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Super Key** | Yes | Yes | Yes | Any set of columns that uniquely identifies a row |
| **Candidate Key** | Yes | No (theory) / SQL `UNIQUE` allows `NULL`* | Yes | Minimal set of columns that uniquely identifies a row |
| **Primary Key** | Yes | **No** | **No (Only 1)** | Main identifier for records in a table |
| **Alternate Key** | Yes | No (theory) / SQL `UNIQUE` allows `NULL`* | Yes | Candidate keys not selected as the Primary Key |
| **Foreign Key** | No (duplicates allowed) | Yes | Yes | Establishes relationships & referential integrity |
| **Composite Key** | Yes | No (if PK) | Yes | Uniquely identifies rows using 2+ columns combined |

*\*In SQL, the standard, MySQL, and PostgreSQL allow multiple `NULL`s in a `UNIQUE` column (`NULL != NULL`); SQL Server restricts `UNIQUE` to a single `NULL` unless filtered.*

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[02 - Relational Constraints & NULLs]] — Entity integrity and referential integrity rules
- [[01 - SQL Basics, DDL, Constraints & DML]] — Defining PRIMARY KEY, UNIQUE & FOREIGN KEY in SQL
- [[01 - Functional Dependencies & Keys]] — Finding candidate keys algorithmically via attribute closure
- [[01 - Index Fundamentals & Classification]] — Primary, secondary & clustered indexes built on keys
<!-- DBMS-LINKS-END -->
