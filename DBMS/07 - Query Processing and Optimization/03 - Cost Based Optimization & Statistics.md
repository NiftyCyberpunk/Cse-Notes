# Cost-Based Optimization & Statistics

> [!abstract] Chapter Goal
> Understand how a modern **Cost-Based Optimizer (CBO)** replaces guesswork with math—using **catalog statistics** and **histograms** to estimate how many rows each operator will output, and choosing the **physical query plan** with the lowest predicted I/O and CPU cost.

> [!info] Running Example Query (Continued from Chapters 1 & 2)
> ```sql
> SELECT c.name, o.total_amount
> FROM customers c
> JOIN orders o ON c.customer_id = o.customer_id
> WHERE c.city = 'Kanpur' AND o.total_amount > 5000;
> ```

---

## 1. Statistics and Histograms

A Cost-Based Optimizer cannot run every possible plan to see which is fastest. Instead, it relies on lightweight metadata stored in the **System Catalog** (updated periodically via `ANALYZE` or auto-vacuum).

### Core Catalog Statistics Stored per Table $R$

| Statistic | Symbol | Meaning |
| :--- | :---: | :--- |
| **Number of Tuples (Rows)** | $n_R$ or $T(R)$ | Total rows in table $R$ |
| **Number of Disk Blocks** | $b_R$ or $B(R)$ | Total disk pages occupied by $R$ |
| **Blocking Factor** | $f_R$ | Average number of tuples per disk block |
| **Number of Distinct Values** | $V(A, R)$ | Distinct values of attribute $A$ in $R$ (Cardinality) |
| **Min / Max Values** | $\min(A), \max(A)$ | Lowest and highest values of $A$ (for range estimates) |
| **Index Height & Leaf Pages** | $h_I, L_I$ | B+ Tree depth and number of leaf blocks |
| **Null Fraction** | $f_{\text{null}}$ | Percentage of rows where $A$ is `NULL` |

### Why Simple Averages Fail: Data Skew
If you only store $n_R$ and $V(A, R)$, the optimizer has to assume **uniform distribution** (every value appears equally often).
* **Problem:** Real-world data is **skewed**! In `orders`, 90% of `status` values might be `'DELIVERED'` and only 0.5% `'FAILED'`, or 80% of `total_amount` values might be under `2000`.
* **Solution:** **Histograms** (and **Most Common Values / MCV lists**).

### Histograms
A **histogram** divides a column's range of values into a small number of **buckets** (e.g., 100 buckets in PostgreSQL) and records how many rows fall into each bucket.

| Histogram Type | How Buckets Are Divided | Pros & Cons |
| :--- | :--- | :--- |
| **Equi-Width Histogram** | Every bucket spans the **exact same value range** (e.g., `0–1000`, `1000–2000`, `2000–3000`). Stores the row count in each bucket. | Simple to build, **bad for skewed data** (one bucket may hold 90% of rows while others are nearly empty). |
| **Equi-Depth (Equi-Height) Histogram** | Every bucket holds roughly the **same number of rows** (e.g., 10,000 rows per bucket). Stores the value boundaries of each bucket. | **Much more accurate for skewed data**—narrow buckets in dense regions, wide buckets in sparse regions. *(Standard in PostgreSQL, Oracle, SQL Server.)* |

> [!tip] Most Common Values (MCV) List
> Modern databases (like PostgreSQL) pair an **Equi-Depth Histogram** with an **MCV list** storing the exact frequencies of the top $K$ most frequent values (e.g., `'DELIVERED' = 90%`), and build the histogram only on the remaining non-MCV values.

---

## 2. Cardinality & Selectivity Estimation

Before costing a plan, the optimizer estimates the **output row count (Cardinality)** of every operator using **Selectivity Factors ($SF$)**—the fraction of rows expected to survive a predicate ($0 \le SF \le 1$; a **smaller** $SF$ means a *more selective* filter that discards more rows, inverse to the column selectivity ratio $\text{Distinct}/N$ in Unit 06).

$$\text{Estimated Rows} = n_R \times SF$$

### Standard Estimation Formulas (Uniformity & Independence Assumptions)

| Predicate Type | Selectivity Factor ($SF$) | Estimated Output Rows |
| :--- | :---: | :---: |
| **Equality on Key (`A = v`)** | $\frac{1}{n_R}$ | $1$ |
| **Equality on Non-Key (`A = v`)** | $\frac{1}{V(A, R)}$ | $\frac{n_R}{V(A, R)}$ |
| **Range (`A > v`)** | $\frac{\max(A) - v}{\max(A) - \min(A)}$ | $n_R \times SF$ *(or sum histogram buckets $> v$)* |
| **Conjunction (`p1 AND p2`)** | $SF(p_1) \times SF(p_2)$ | Assumes $p_1$ and $p_2$ are independent |
| **Disjunction (`p1 OR p2`)** | $SF(p_1) + SF(p_2) - SF(p_1) \cdot SF(p_2)$ | Inclusion-exclusion principle |
| **Negation (`NOT p`)** | $1 - SF(p)$ | Complement of $p$ |
| **Equi-Join ($R \bowtie_{A=B} S$)** | $\frac{1}{\max(V(A, R),\; V(B, S))}$ | $\frac{n_R \times n_S}{\max(V(A, R),\; V(B, S))}$ |

> [!example] Worked Estimation on Our Running Query
> Suppose our catalog statistics are:
> * `customers`: $n_C = 100{,}000$ rows, $V(\text{city}, C) = 200$ distinct cities, $V(\text{customer\_id}, C) = 100{,}000$.
> * `orders`: $n_O = 1{,}000{,}000$ rows, $V(\text{customer\_id}, O) = 100{,}000$, and a histogram shows **10%** of orders have `total_amount > 5000`.
>
> **Step 1: Estimate filtered `customers` ($\sigma_{\text{city}=\text{'Kanpur'}}(C)$)**
> $$n_{C'} = \frac{100{,}000}{200} = \mathbf{500 \text{ rows}}$$
>
> **Step 2: Estimate filtered `orders` ($\sigma_{\text{total\_amount}>5000}(O)$)**
> $$n_{O'} = 1{,}000{,}000 \times 0.10 = \mathbf{100{,}000 \text{ rows}}$$
>
> **Step 3: Estimate Join Output ($C' \bowtie O'$)**
> $$n_{\text{join}} = \frac{n_{C'} \times n_{O'}}{\max(V(\text{customer\_id}, C'),\; V(\text{customer\_id}, O'))} = \frac{500 \times 100{,}000}{100{,}000} = \mathbf{500 \text{ rows}}$$
>
> Because $n_{C'} = 500$ is tiny, the optimizer immediately knows `customers` should be the **build (inner) table** in a Hash Join or the **outer table** in an Index Nested Loop Join!

---

## 3. Cost-Based Optimization (CBO)

A **Cost-Based Optimizer** explores the space of equivalent physical plans, estimates the total resource cost of each, and picks the **minimum-cost plan**.

### The Cost Formula
A plan's total cost is a weighted sum of **Disk I/O**, **CPU**, and (in distributed systems) **Network** costs:

$$\text{Total Cost} = (W_{\text{IO}} \times \text{Disk Pages Read/Written}) + (W_{\text{CPU}} \times \text{Tuples Processed})$$

* Historically, **Disk I/O** dominated ($W_{\text{IO}} \gg W_{\text{CPU}}$).
* Even on modern SSDs, **Random I/O** (e.g., jumping around in an Index Scan) is weighted higher than **Sequential I/O** (e.g., a Seq Scan)—for example, PostgreSQL's defaults are `seq_page_cost = 1.0` vs. `random_page_cost = 4.0` (often tuned to `1.1` on NVMe SSDs).

### The Three Decisions a CBO Makes
1. **Access Path Selection:** Should I read `customers` using a `Seq Scan`, `Index Scan`, `Bitmap Index Scan`, or `Index-Only Scan`?
2. **Join Ordering:** For a 4-table join $A \bowtie B \bowtie C \bowtie D$, there are $4! = 24$ linear join orders (and even more bushy trees!). Picking the wrong order can blow up intermediate results from 100 rows to 100 million rows.
   * **Dynamic Programming (System R Algorithm):** Classic CBOs use bottom-up dynamic programming to find the optimal **left-deep join tree** without brute-forcing all permutations.
3. **Join Algorithm Selection:** Should I execute each join as a **Nested Loop Join**, **Hash Join**, or **Sort-Merge Join**? *(Covered in detail in [[04 - Physical Execution, Join Algorithms & Performance Tuning]].)*

### Why Cost-Based Optimizers Sometimes Pick Bad Plans
1. **Stale Statistics:** Bulk inserts/deletes happened, but `ANALYZE` hasn't run yet $\implies$ optimizer thinks a 1,000,000-row table only has 50 rows.
2. **Correlated Columns (Broken Independence Assumption):**
   * Example: `WHERE make = 'Honda' AND model = 'Civic'`.
   * The optimizer multiplies $SF(\text{Honda}) \times SF(\text{Civic})$, drastically **underestimating** the row count because every `'Civic'` is *already* a `'Honda'`!
   * *(Fix: Multi-column / extended statistics, e.g., `CREATE STATISTICS` in PostgreSQL.)*
3. **Search Space Pruning:** For queries joining 12+ tables, testing every plan is impossible, so the optimizer switches to heuristics or genetic algorithms (like PostgreSQL's `GEQO`).

---

## Quick-Reference Cheat Sheet

| Concept | Core Formula / Fact |
| :--- | :--- |
| **Equi-Width vs. Equi-Depth** | Equi-Depth (same row count per bucket) handles **skewed data** much better. |
| **Equality Selectivity** | $SF = 1 / V(A, R)$ |
| **AND Selectivity** | $SF(p_1 \land p_2) = SF(p_1) \times SF(p_2)$ *(assumes independence)* |
| **Join Cardinality** | $(n_R \times n_S) / \max(V(A, R), V(B, S))$ |
| **CBO Cost Model** | $\text{Cost} = W_{\text{IO}} \cdot \text{Pages} + W_{\text{CPU}} \cdot \text{Tuples}$ |
| **Fix for Bad Estimates** | Run `ANALYZE` (fresh stats) or add extended multi-column statistics. |

---

**Previous Chapter:** [[02 - Logical Optimization & Query Rewriting]]
**Next Chapter:** [[04 - Physical Execution, Join Algorithms & Performance Tuning]] *(Pipelining vs. Materialization, Nested Loop / Hash / Sort-Merge Joins, and practical SQL performance tuning).*

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[03 - Practical Index Design]] — Cardinality, index selectivity & composite key ordering
- [[04 - Execution Plans & Performance Trade-offs]] — Spotting stale statistics in EXPLAIN ANALYZE
<!-- DBMS-LINKS-END -->
