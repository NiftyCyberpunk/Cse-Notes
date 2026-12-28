# Physical Execution, Join Algorithms & Performance Tuning

> [!abstract] Chapter Goal
> Understand how the **Query Execution Engine** physically runs the winning plan from [[03 - Cost Based Optimization & Statistics]], master the three core **Join Algorithms** (Nested Loop, Hash, and Sort-Merge) with their I/O costs, and apply everything in a practical **Query Performance Optimization** checklist.

> [!info] Running Example Query (Final Stage)
> ```sql
> SELECT c.name, o.total_amount
> FROM customers c
> JOIN orders o ON c.customer_id = o.customer_id
> WHERE c.city = 'Kanpur' AND o.total_amount > 5000;
> ```
> From Chapter 3: filtered `customers` ($C'$) has $\approx 500$ rows, and filtered `orders` ($O'$) has $\approx 100{,}000$ rows.

---

## 1. Query Execution

Once the Cost-Based Optimizer outputs a **Physical Query Plan**, the **Query Executor** evaluates the operator tree **bottom-up** to produce the final rows.

### Materialization vs. Pipelining

| Strategy | How It Works | Pros & Cons |
| :--- | :--- | :--- |
| **Materialization** | Each operator runs to completion and writes its **entire intermediate result** to a temporary table (in RAM or on disk) before the parent operator starts. | **Simple**, but high memory/disk I/O overhead and high startup latency. Required for **blocking operators** (e.g., `Sort`, `Hash Build`, `GROUP BY`). |
| **Pipelining (Streaming)** | Tuples are passed **one at a time (or in small batches)** directly from child operator to parent operator without storing intermediate tables. | **Very low memory**, fast first-row response (great for `LIMIT`). Used whenever operators are non-blocking (`Filter`, `Project`, `Index Scan`). |

### The Volcano (Iterator) Execution Model
Most classic RDBMS engines (PostgreSQL, MySQL, Oracle, SQL Server) use the **pull-based Iterator (Volcano) Model**. Every physical operator implements three simple methods:
1. **`open()`:** Initializes state (opens file/index, allocates hash table).
2. **`next()`:** Pulls the next matching tuple from its child(ren), processes it, and returns **one tuple** up the tree (or `EOF` when done).
3. **`close()`:** Frees memory and closes resources.

> [!note] Modern Evolution: Vectorized Execution
> Analytical databases (DuckDB, ClickHouse, Snowflake) extend the Volcano model to **Vectorized Execution**—passing **batches of 1,024–4,096 tuples** per `next()` call instead of 1 tuple at a time, drastically reducing CPU function-call overhead and leveraging SIMD instructions.

---

## 2. Join Algorithms

Joins are the most expensive operators in relational databases. Let $R$ be the **outer (left)** relation with $b_R$ disk blocks and $n_R$ tuples, and $S$ be the **inner (right)** relation with $b_S$ disk blocks and $n_S$ tuples.

---

### 1. Nested Loop Join (NLJ)

#### A. Simple (Tuple-at-a-Time) Nested Loop Join
For every tuple $r \in R$, scan every tuple $s \in S$ and output $(r, s)$ if they match.
* **I/O Cost:** $b_R + (n_R \times b_S)$ *(terrible if $R$ is large)*.

#### B. Block Nested Loop Join (BNLJ)
Instead of scanning $S$ once per *tuple* of $R$, load a **chunk (block or buffer)** of $R$ into RAM and scan $S$ once per *chunk* of $R$.
* **I/O Cost (with $M$ memory buffers):**
  $$b_R + \left\lceil \frac{b_R}{M - 2} \right\rceil \times b_S$$
* **Rule:** Always put the **smaller table** on the **outer** loop ($R$).

#### C. Index Nested Loop Join (INLJ)
If the **inner table** $S$ has an **index** on the join column:
* For every tuple $r \in R$, probe the B+ Tree index on $S$ directly instead of scanning $S$.
* **I/O Cost:** $b_R + (n_R \times c)$, where $c$ is the cost of one index lookup (typically $2\text{–}4$ page reads).
* **Best For:** Small outer table ($R$) joined with a large, **indexed** inner table ($S$)—and it works for **any** join condition (`=`, `<`, `>`, `BETWEEN`).

---

### 2. Hash Join

The **workhorse algorithm** for large **equi-joins** (`R.a = S.b`) when neither input is sorted or indexed.

#### Two Phases (In-Memory Hash Join)
1. **Build Phase:** Read the **smaller** relation ($R$), hash each tuple's join key $h(r.a)$, and insert it into an **in-memory hash table**.
2. **Probe Phase:** Stream through the **larger** relation ($S$), compute $h(s.b)$, and probe the hash table in **$O(1)$** time to find matching $R$ tuples.

#### Grace Hash Join (When $R$ Doesn't Fit in RAM)
* **Partition Phase:** Hash both $R$ and $S$ using $h_1$ into $k$ matching disk partitions ($R_1 \dots R_k$ and $S_1 \dots S_k$) so each partition fits in RAM.
* **Join Phase:** Load each pair $(R_i, S_i)$ into RAM and run an in-memory hash join using a second hash function $h_2$.

* **I/O Cost:**
  * Fits in RAM: **$b_R + b_S$** (reads each table just once!).
  * Spills to disk (Grace Hash Join): **$3(b_R + b_S)$**.
* **Limitation:** Works **ONLY for equality joins (`=`)**—cannot be used for `<`, `>`, or `BETWEEN`.

---

### 3. Sort-Merge Join

Combines sorting with a single linear merge pass—similar to the merge step of Merge Sort.

#### Two Phases
1. **Sort Phase:** Sort both $R$ and $S$ on the join attribute (skipped if an input is **already sorted**, e.g., via a B+ Tree index!).
2. **Merge Phase:** Walk two pointers down $R$ and $S$ in parallel, emitting matching pairs in a single linear pass.

* **I/O Cost:**
  * Already sorted: **$b_R + b_S$**.
  * Needs external sorting: $\text{Sort}(R) + \text{Sort}(S) + (b_R + b_S)$.
* **Best For:**
  * Very large tables that **don't fit in RAM** (handles disk spills gracefully).
  * Queries that already need sorted output (`ORDER BY` or `GROUP BY` on the join key).
  * **Equality joins (`=`)** cleanly in a single linear merge pass *(standard RDBMS Merge Join is restricted to `=`; non-equi `<`/`>` breaks linear merging unless specialized band/range-merge variants are used)*.

---

### Join Algorithms Master Comparison

| Algorithm | Best When... | Supports Non-Equi (`<`, `>`)? | Typical I/O Cost (Best Case) |
| :--- | :--- | :---: | :--- |
| **Index Nested Loop** | Small outer table + indexed inner table | **Yes** | $b_R + n_R \cdot c$ |
| **Hash Join** | Medium/large **equi-join**, unsorted, smaller side fits in RAM | **No (`=` only)** | $b_R + b_S$ (or $3(b_R + b_S)$ on spill) |
| **Sort-Merge Join** | Huge tables, already sorted inputs, or `ORDER BY` on join key | **No** *(standard `=` only)* | $b_R + b_S$ (if sorted) |

> [!example] Applying This to Our Running Query
> In our running query, $C'$ has only **500 rows** and $O'$ has **100,000 rows**:
> * If `orders(customer_id)` has an **index**, the optimizer may pick **Index Nested Loop Join** ($C'$ outer $\rightarrow$ probe `orders` index).
> * If `orders` is scanned sequentially for `total_amount > 5000`, the optimizer will pick **Hash Join** (build a tiny 500-row hash table from $C'$ in RAM, then stream $O'$ to probe it in one pass!).

---

## 3. Query Performance Optimization (Practical Tuning Checklist)

Everything in Units 1–3 comes together when you tune a slow production query. Follow this systematic workflow:

### 1. Measure First with `EXPLAIN ANALYZE`
* Never guess—inspect the actual execution plan.
* Look for **high-cost nodes**, unexpected **`Seq Scan`s**, **`Sort` / `Hash` spills to disk**, and big gaps between **estimated rows** vs. **actual rows**.

### 2. Fix Stale Statistics
* If estimated rows $\ll$ actual rows, run `ANALYZE table_name;` so the Cost-Based Optimizer has accurate histograms and row counts.

### 3. Write Sargable `WHERE` Clauses
* Keep indexed columns **bare** (no functions, casts, or math on the column side) so Predicate Pushdown can trigger an Index Scan:
  * Bad: `WHERE LOWER(email) = 'a@b.com'` *(unless you have a functional index)*
  * Good: `WHERE created_at >= '2026-01-01' AND created_at < '2027-01-01'`

### 4. Design Targeted Indexes
* Use **Composite Indexes** ordered by **ESR (Equality $\rightarrow$ Sort $\rightarrow$ Range)**.
* Use **Covering Indexes (`INCLUDE`)** on hot read queries to achieve **Index-Only Scans**.
* Always index **Foreign Keys** used in `JOIN`s.

### 5. Reduce Data Volume Early
* Avoid `SELECT *`—fetch only the columns you need (helps **Projection Pushdown** and **Covering Indexes**).
* Filter as early as possible and paginate large results with `LIMIT` (prefer **keyset pagination** `WHERE id > last_id LIMIT 20` over slow `OFFSET 100000`).
* Replace slow correlated subqueries with **`JOIN`s** or **`EXISTS`**.

---

## Master Unit Cheat Sheet (Chapters 1–4)

| Chapter | Core Concepts | Key Takeaway |
| :--- | :--- | :--- |
| **Ch. 1: Architecture & Plans** | Parser, Validator, Translator, Logical vs. Physical Plan | Declarative SQL $\rightarrow$ AST $\rightarrow$ Relational Algebra (Logical) $\rightarrow$ Executable Algorithms (Physical). |
| **Ch. 2: Logical Optimization** | RBO, Query Rewriting, Predicate & Projection Pushdown | Push `WHERE` ($\sigma$) and `SELECT` ($\pi$) as close to base tables as possible to shrink intermediate data. |
| **Ch. 3: Cost-Based & Stats** | Equi-Depth Histograms, Selectivity, CBO Cost Model | Uses catalog stats to estimate row counts and pick the lowest-cost scan, join order, and join algorithm. |
| **Ch. 4: Execution & Joins** | Pipelining/Volcano, Nested Loop, Hash, Sort-Merge, Tuning | Pick **Index NLJ** (small + indexed), **Hash Join** (large equi-join), or **Sort-Merge** (sorted/huge); always verify with `EXPLAIN ANALYZE`. |

---

**Previous Chapter:** [[03 - Cost Based Optimization & Statistics]]
**Unit Complete!** Return to [[01 - Query Processing Architecture & Query Plans]] for revision.

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[03 - Joins & Set Operations]] — SQL join types executed by these algorithms
- [[03 - Practical Index Design]] — Designing indexes for INLJ & covering scans
- [[04 - Execution Plans & Performance Trade-offs]] — Reading EXPLAIN ANALYZE costs & scan operators
- [[02 - Buffer Management & Memory Caching]] — RAM buffer frames & avoiding disk spills
<!-- DBMS-LINKS-END -->
