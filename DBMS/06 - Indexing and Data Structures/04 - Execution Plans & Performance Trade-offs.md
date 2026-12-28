# Execution Plans & Performance Trade-offs

> [!abstract] Chapter Goal
> Learn how the database's **Query Optimizer** decides between an **Index Scan** and a **Full Table Scan**, how to read **Query Execution Plans** using `EXPLAIN` and `EXPLAIN ANALYZE`, and how to weigh the hidden storage and write costs of **Indexing Trade-offs**.

> [!info] Running Example Table (Continued from Chapter 3)
> ```sql
> orders(order_id, customer_id, status, created_at, total_amount)
> ```

---

## 1. Index Scan vs. Full Table Scan

Having an index on a column does **not** guarantee the database will use it. The **Cost-Based Optimizer (CBO)** estimates the I/O and CPU cost of each access path and picks the cheapest one.

### Full Table Scan (`Seq Scan` / `ALL`)
* Reads **every single page** of the table from start to finish in **sequential I/O** order.
* **When it wins:**
  * The table is very small (fits in a few pages).
  * The query returns a **large fraction** of the table (typically $> 10\text{–}20\%$, i.e., low selectivity).
  * No usable index exists for the `WHERE` clause (or the Leftmost Prefix Rule is violated).

### Index Scan (and Variants)
* Traverses the B+ Tree to locate matching entries, reading only a tiny fraction of the table.
* **Three Common Variants:**
  1. **Index-Only Scan:** All needed columns are in the index ([[03 - Practical Index Design#4. Covering Indexes (Index-Only Scans)|Covering Index]]) $\implies$ **0 table page reads**.
  2. **Index Scan:** Reads index leaf entries, then fetches each matching row from the main table (random I/O). Best when very few rows match (high selectivity).
  3. **Bitmap Index Scan (PostgreSQL):** Collects all matching row pointers from the index into an in-memory bitmap, sorts them by disk page, and then reads each table page **once in sequential order**. Best for medium selectivity (too many rows for random I/O, too few for a full scan).

| Access Method | Disk I/O Pattern | Best Selectivity |
| :--- | :--- | :--- |
| **Index-Only Scan** | Index pages only | Any (fastest possible) |
| **Index Scan** | Random I/O (index $\rightarrow$ table hops) | Very high (returns $< 5\%$ of rows) |
| **Bitmap Index Scan** | Index $\rightarrow$ sorted sequential table reads | Medium (returns $\sim 5\text{–}20\%$ of rows) |
| **Full Table Scan (`Seq Scan`)** | Pure sequential I/O | Low (returns $> 20\%$ of rows) or tiny tables |

> [!warning] Why Your Index Might Be Ignored (Common SQL Traps)
> Even on a high-selectivity column, the planner will fall back to a **Full Table Scan** if you write non-sargable queries:
> * **Wrapping the column in a function:** `WHERE YEAR(created_at) = 2026` *(Fix: `WHERE created_at >= '2026-01-01' AND created_at < '2027-01-01'`)*
> * **Leading wildcard:** `WHERE email LIKE '%@gmail.com'` *(B+ Tree only matches prefixes like `'alice%'`)*
> * **Implicit type mismatch:** Comparing a `VARCHAR` column to an integer (`WHERE phone = 9876543210`).

---

## 2. Query Execution Plans

When you send a SQL query to a database, it does not execute it blindly. It passes through three stages:

1. **Parser:** Checks SQL syntax and verifies table/column names.
2. **Query Optimizer (Planner):** Uses **table statistics** (row counts, histograms, distinct value counts) to generate candidate plans and picks the one with the lowest estimated **cost**.
3. **Executor:** Runs the chosen **Query Execution Plan**—a tree of physical operators (scans, joins, sorts, aggregates) executed **bottom-up** (innermost indented nodes run first).

### Key Operators You Will See in Plans
* **Scan Operators:** `Seq Scan`, `Index Scan`, `Index Only Scan`, `Bitmap Heap Scan`
* **Join Operators:**
  * `Nested Loop Join` (great when outer set is small and inner table has an index)
  * `Hash Join` (great for large, unsorted equality joins)
  * `Merge Join` (great when both inputs are already sorted, e.g., via B+ Tree indexes)
* **Other Operators:** `Sort`, `Aggregate`, `Limit`, `Filter`

---

## 3. `EXPLAIN` and `EXPLAIN ANALYZE`

These are your primary diagnostic tools for verifying whether an index is actually being used.

| Command | Executes the Query? | What It Shows | Safe on `UPDATE`/`DELETE`? |
| :--- | :---: | :--- | :---: |
| **`EXPLAIN`** | **No** | Optimizer's **estimated** plan, cost, and row counts | **Yes** (read-only) |
| **`EXPLAIN ANALYZE`** | **Yes!** | Estimated plan **PLUS actual** execution time, actual rows, and loops | **No!** Wrap in `BEGIN; ... ROLLBACK;` |

> [!example] Reading a PostgreSQL `EXPLAIN ANALYZE` Output
> **Query:**
> ```sql
> EXPLAIN ANALYZE
> SELECT created_at, total_amount
> FROM orders
> WHERE customer_id = 10 AND status = 'PAID';
> ```
>
> **Output (with Covering Index `idx_orders_covering`):**
> ```text
> Index Only Scan using idx_orders_covering on orders
>   (cost=0.43..8.45 rows=3 width=16)
>   (actual time=0.021..0.024 rows=3 loops=1)
>   Index Cond: ((customer_id = 10) AND (status = 'PAID'))
>   Heap Fetches: 0
> Planning Time: 0.112 ms
> Execution Time: 0.045 ms
> ```

### How to Read the Key Numbers
* **`cost=0.43..8.45`**: Arbitrary cost units (`startup cost .. total cost`). Startup cost is the work before the first row is returned; total cost is the work to return all rows.
* **`rows=3` (estimated) vs. `rows=3` (actual)**: If these two numbers are wildly different (e.g., estimated `10`, actual `500,000`), your table statistics are stale—run `ANALYZE orders;`!
* **`actual time=0.021..0.024`**: Real wall-clock time in **milliseconds** (`first row .. last row`).
* **`Index Cond` vs. `Filter`**:
  * `Index Cond`: Filtered directly inside the B+ Tree (fast!).
  * `Filter`: Rows were fetched first and then discarded afterward (indicates a missing or poorly ordered index).
* **`Heap Fetches: 0`**: Confirms a true **Index-Only Scan** with zero main-table lookups.

---

## 4. Indexing Trade-offs

Indexes are **not free**. Every index you add speeds up *specific reads* while slowing down *every write* and consuming disk and RAM.

### The Four Hidden Costs of Over-Indexing

1. **Write Amplification (`INSERT`, `UPDATE`, `DELETE`):**
   * Every time a row is inserted or deleted, the database must update the main table **plus every single index** on that table (potentially triggering B+ Tree page splits and rebalancing).
   * Updating an indexed column requires deleting the old index entry and inserting the new one.
2. **Disk Storage Overhead:**
   * A table with 5–6 secondary/composite indexes can easily have its **indexes take up more disk space than the table itself**.
3. **RAM / Buffer Pool Pressure:**
   * Indexes compete with table data for precious RAM cache (buffer pool). Unused indexes pollute memory and cause more disk I/O for active queries.
4. **Slower Query Planning:**
   * More indexes mean more candidate plans for the optimizer to evaluate on every query.

### Practical Golden Rules for Indexing
* **Do** index Primary Keys, Foreign Keys (for `JOIN`s), and columns frequently used in `WHERE`, `ORDER BY`, and `GROUP BY`.
* **Do** prefer **one well-ordered composite index** over multiple single-column indexes.
* **Don't** index tiny tables (a full scan is already instantaneous).
* **Don't** blindly index low-selectivity columns or write-heavy logging tables that are rarely queried.
* **Always** verify with `EXPLAIN ANALYZE` and periodically drop unused indexes.

---

## Master Unit Cheat Sheet (Chapters 1–4)

| Chapter | Core Concepts | Key Takeaway |
| :--- | :--- | :--- |
| **Ch. 1: Fundamentals** | Primary/Secondary, Clustered/Non-Clustered, Dense/Sparse, Multi-Level | Max **1** clustered/primary index per table; multi-level trees cut disk reads from $O(B)$ to $O(\log_{fo} B)$. |
| **Ch. 2: Data Structures** | B-Tree, B+ Tree, Splits/Merges, Hash Index | **B+ Tree** is the default (high fan-out + linked leaves for ranges); **Hash** is $O(1)$ for `=` only. |
| **Ch. 3: Practical Design** | Unique, Composite, Leftmost Prefix, ESR Rule, Covering, Selectivity | Order composite keys **Equality $\rightarrow$ Sort $\rightarrow$ Range**; use **Covering Indexes** for zero table lookups. |
| **Ch. 4: Plans & Trade-offs** | Index vs. Seq Scan, `EXPLAIN ANALYZE`, Write Overhead | Always verify plans with `EXPLAIN ANALYZE`; every index accelerates reads at the cost of writes and storage. |

---

**Previous Chapter:** [[03 - Practical Index Design]]
**Unit Complete!** Return to [[01 - Index Fundamentals & Classification]] for revision.

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[01 - Query Processing Architecture & Query Plans]] — How logical plans become physical execution plans
- [[03 - Cost Based Optimization & Statistics]] — How CBO chooses Index Scan vs. Seq Scan
- [[04 - Physical Execution, Join Algorithms & Performance Tuning]] — Join operators & practical query tuning
- [[02 - Buffer Management & Memory Caching]] — How unused indexes compete for Buffer Pool RAM
<!-- DBMS-LINKS-END -->
