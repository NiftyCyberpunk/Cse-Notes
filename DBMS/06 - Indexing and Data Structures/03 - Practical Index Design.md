# Practical Index Design

> [!abstract] Chapter Goal
> Move from internal B+ Tree mechanics ([[02 - Index Data Structures]]) to **real-world schema design**: choosing the right index type, ordering columns in composite indexes using the **Leftmost Prefix Rule**, avoiding table lookups with **Covering Indexes**, and evaluating index usefulness via **Selectivity and Cardinality**.

> [!info] Running Example Table (Chapters 3 & 4)
> Throughout this chapter and [[04 - Execution Plans & Performance Trade-offs]], we will use an e-commerce `orders` table:
> ```sql
> orders(order_id, customer_id, status, created_at, total_amount)
> ```

---

## 1. Unique Indexes

A **Unique Index** enforces that **no two rows** in a table can have the same value (or combination of values) in the indexed column(s).

### Key Facts
* **Dual Role:** Acts as both a **data integrity constraint** (prevents duplicate emails, usernames, or order numbers) and a **performance optimization**.
* **Automatic Creation:** Databases automatically create a unique index behind the scenes whenever you define a `PRIMARY KEY` or `UNIQUE` constraint.
* **Query Planner Bonus:** When searching a unique index with `=`, the database engine knows it can **stop immediately** after finding the first matching row (no need to scan further for duplicates).
* **NULL Handling:** In most SQL databases (PostgreSQL, MySQL), multiple `NULL` values are allowed in a unique index because `NULL != NULL` in SQL. *(SQL Server is a notable exception, allowing only one `NULL` by default.)*

```sql
CREATE UNIQUE INDEX idx_users_email ON users(email);
```

---

## 2. Composite Indexes (Multi-Column Indexes)

A **Composite Index** (also called a **Compound** or **Concatenated Index**) is a single B+ Tree index built on **two or more columns** in a specific order.

```sql
CREATE INDEX idx_orders_cust_status_date
ON orders (customer_id, status, created_at);
```

### How It Is Sorted Internally
A composite B+ Tree sorts entries **lexicographically (like a phonebook sorted by `Last Name, First Name`)**:
1. First, all rows are sorted by `customer_id`.
2. Within the *same* `customer_id`, rows are sorted by `status`.
3. Within the *same* `(customer_id, status)`, rows are sorted by `created_at`.

Because the sort order depends strictly on column sequence, **column order is the single most important decision** when creating a composite index.

---

## 3. The Leftmost Prefix Rule

Because a composite B+ Tree on `(A, B, C)` is sorted first by `A`, then by `B`, then by `C`, the database can only use the index efficiently if your query filters on a **contiguous prefix starting from the leftmost column (`A`)**.

For an index on `(customer_id, status, created_at)`:

| `WHERE` Clause | Uses Index? | Why? |
| :--- | :---: | :--- |
| `WHERE customer_id = 10` | **Yes** | Matches leftmost column `(A)` |
| `WHERE customer_id = 10 AND status = 'PAID'` | **Yes** | Matches prefix `(A, B)` |
| `WHERE customer_id = 10 AND status = 'PAID' AND created_at > '2026-01-01'` | **Yes** | Matches full prefix `(A, B, C)` |
| `WHERE status = 'PAID' AND customer_id = 10` | **Yes** | Query optimizer reorders `AND` conditions to `(A, B)` |
| `WHERE status = 'PAID'` | **No** | Skips leftmost column `customer_id` (`A`) |
| `WHERE created_at > '2026-01-01'` | **No** | Skips `A` and `B` |
| `WHERE customer_id = 10 AND created_at > '2026-01-01'` | **Partial** | Uses `customer_id` (`A`) via index, then filters `created_at` manually |

> [!important] The Equality-Before-Range Rule (ESR Rule)
> Once a query uses a **range condition** (`>`, `<`, `BETWEEN`, `LIKE 'abc%'`) on a column, the B+ Tree **cannot** use any columns to its right for fast index lookups—because within a range of `A`, the values of `B` are no longer globally sorted!
>
> **Golden Rule for Ordering Composite Index Columns (ESR):**
> 1. **E — Equality** columns first (`=`, single-value equality; note that multi-value `IN (1, 2)` behaves like a union of ranges and breaks sort elimination for `S`)
> 2. **S — Sort** columns next (`ORDER BY`)
> 3. **R — Range** columns last (`>`, `<`, `BETWEEN`)

---

## 4. Covering Indexes (Index-Only Scans)

Normally, when a query uses a **non-clustered index**, the database does a two-step lookup:
1. Search the B+ Tree index to find the matching row pointer (`RID` or `PK`).
2. Jump to the main table (heap / clustered index) to fetch the other columns in `SELECT` — this extra random disk read is called a **key lookup** (or **bookmark lookup**).

A **Covering Index** is an index that **contains every single column needed by a query** (`SELECT`, `WHERE`, `JOIN`, `ORDER BY`).

* **Result:** The database answers the entire query directly from the index leaf pages **without ever touching the main table**—this is called an **Index-Only Scan** (the fastest possible index read).

> [!example] Turning a Regular Lookup into an Index-Only Scan
> **Query:**
> ```sql
> SELECT created_at, total_amount
> FROM orders
> WHERE customer_id = 10 AND status = 'PAID';
> ```
>
> * With `INDEX (customer_id, status)`: Finds matching rows in the index, then jumps to the `orders` table to fetch `created_at` and `total_amount`.
> * With a **Covering Index** (using `INCLUDE` in PostgreSQL/SQL Server, or adding to the key in MySQL):
>   ```sql
>   CREATE INDEX idx_orders_covering
>   ON orders (customer_id, status)
>   INCLUDE (created_at, total_amount);
>   ```
>   Now `created_at` and `total_amount` sit right inside the leaf pages $\implies$ **Zero table reads!**

---

## 5. Index Selectivity and Cardinality

Not every column deserves an index. The query planner decides whether an index is worth using based on **Cardinality** and **Selectivity**.

### Cardinality
* The **number of distinct (unique) values** in a column.
* **High Cardinality:** `order_id`, `email`, `timestamp` (millions of unique values).
* **Low Cardinality:** `is_active` (2 values: `true`/`false`), `status` (4 values: `PENDING`, `PAID`, `SHIPPED`, `CANCELLED`).

### Selectivity
* A normalized ratio (between $0$ and $1$) measuring how well a column narrows down the table:

$$\text{Selectivity} = \frac{\text{Cardinality (Distinct Values)}}{\text{Total Number of Rows}}$$

* **High Selectivity ($\approx 1.0$):** Each value matches very few rows (e.g., `order_id` has selectivity $= 1.0$). **Ideal for indexing!**
* **Low Selectivity ($\approx 0.0$):** Each value matches a huge percentage of the table (e.g., `is_active` on 1,000,000 rows has selectivity $= 2 / 1{,}000{,}000 = 0.000002$).

> [!note] Terminology Bridge to Unit 07 (`03 - Cost Based Optimization & Statistics`)
> * **Column/Index Selectivity** (used here): $\text{Distinct} / N \rightarrow$ closer to **$1.0$** is more selective (better index).
> * **Predicate Selectivity Factor ($SF$)** (used by Cost-Based Optimizers in Unit 07): $\text{Matching Rows} / N \rightarrow$ closer to **$0.0$** means fewer surviving rows (more selective filter).

> [!warning] Why Low-Selectivity Indexes Usually Backfire
> If `WHERE is_active = true` matches **50% of the table**, using a non-clustered index would force the database to do 500,000 random disk hops between the index and the table. Reading the whole table sequentially (**Full Table Scan**) is actually much faster!
>
> *Exception:* A low-selectivity column *is* useful if it is **highly skewed** (e.g., 99.9% are `PAID` and you query the 0.1% that are `FAILED`) or used inside a **composite index**.

---

## Quick-Reference Cheat Sheet

| Concept | Core Rule / Takeaway |
| :--- | :--- |
| **Unique Index** | Enforces uniqueness + stops search at first match. |
| **Composite Index** | Sorted lexicographically `(A, B, C)`; column order is critical. |
| **Leftmost Prefix Rule** | Queries must match a contiguous prefix starting from `A`. |
| **ESR Rule** | Order composite columns: **Equality** $\rightarrow$ **Sort** $\rightarrow$ **Range**. |
| **Covering Index** | Includes all `SELECT`/`WHERE` columns $\implies$ **Index-Only Scan** (0 table lookups). |
| **Selectivity** | $\text{Distinct Values} / \text{Total Rows}$; high selectivity ($\approx 1$) = great index candidate. |

---

**Previous Chapter:** [[02 - Index Data Structures]]
**Next Chapter:** [[04 - Execution Plans & Performance Trade-offs]] *(Index Scan vs. Full Table Scan, Query Execution Plans, `EXPLAIN ANALYZE`, and Indexing Trade-offs).*

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[02 - Querying, Filtering & Aggregation]] — Indexing WHERE, GROUP BY & ORDER BY queries
- [[03 - Cost Based Optimization & Statistics]] — Column selectivity vs. predicate selectivity factor (SF)
- [[04 - Physical Execution, Join Algorithms & Performance Tuning]] — Applying ESR and covering indexes during query tuning
<!-- DBMS-LINKS-END -->
