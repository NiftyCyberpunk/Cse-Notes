# Logical Optimization & Query Rewriting

> [!abstract] Chapter Goal
> Learn how a DBMS transforms the naive **Initial Logical Query Plan** from [[01 - Query Processing Architecture & Query Plans]] into a dramatically faster, mathematically equivalent logical plan using **Rule-Based Optimization**, **Query Rewriting**, **Predicate Pushdown**, and **Projection Pushdown**.

> [!info] Running Example Query (Continued from Chapter 1)
> ```sql
> SELECT c.name, o.total_amount
> FROM customers c
> JOIN orders o ON c.customer_id = o.customer_id
> WHERE c.city = 'Kanpur' AND o.total_amount > 5000;
> ```

---

## 1. Query Optimization: Goals & Phases

Because SQL is declarative, a single query can be executed in **hundreds or thousands of mathematically equivalent ways**—and the difference between a bad plan and a good plan can be **milliseconds vs. hours**.

### Core Goals of Query Optimization
1. **Minimize Intermediate Result Sizes:** Shrink the number of rows and columns passed between operators as early as possible.
2. **Minimize Disk I/O, CPU, and Memory:** Avoid unnecessary full scans, huge sorts, and massive temporary tables.
3. **Stay Fast Itself:** Optimization time must be tiny compared to execution time (don't spend 10 seconds optimizing a 5-millisecond query!).

### Two-Phase Optimization Pipeline
Modern optimizers (PostgreSQL, MySQL, Oracle, SQL Server) split optimization into two phases:
1. **Logical Optimization (Rule-Based / Heuristic):** Rewrites the Relational Algebra tree using **equivalence rules** that are *almost always* beneficial—no table statistics needed. *(Covered in this chapter.)*
2. **Physical Optimization (Cost-Based):** Estimates the actual I/O and CPU cost of different join orders, indexes, and join algorithms using table statistics. *(Covered in [[03 - Cost Based Optimization & Statistics]].)*

---

## 2. Rule-Based Optimization (Heuristic Optimization)

**Rule-Based Optimization (RBO)** applies a fixed set of **heuristic (rule-of-thumb) transformations** to the logical query plan.

### Key Equivalence Rules in Relational Algebra
These algebraic laws guarantee that rewriting the tree produces the **exact same result set**:

| Law | Relational Algebra Equivalence | Optimization Use |
| :--- | :--- | :--- |
| **Cascade of Selections** | $\sigma_{p_1 \land p_2}(R) \equiv \sigma_{p_1}(\sigma_{p_2}(R))$ | Splits compound `WHERE` clauses so each filter can move independently |
| **Commutativity of Selection** | $\sigma_{p_1}(\sigma_{p_2}(R)) \equiv \sigma_{p_2}(\sigma_{p_1}(R))$ | Runs the most selective (cheapest) filter first |
| **Commutativity of Join** | $R \bowtie S \equiv S \bowtie R$ | Lets the optimizer put the smaller table on the build/outer side |
| **Associativity of Join** | $(R \bowtie S) \bowtie T \equiv R \bowtie (S \bowtie T)$ | Reorders multi-table joins to keep intermediate results tiny |
| **Selection + Cartesian Product** | $\sigma_{\theta}(R \times S) \equiv R \bowtie_{\theta} S$ | Replaces catastrophic Cartesian products with actual Joins |

### Pros & Cons of Pure Rule-Based Optimization
* **Pros:** Extremely fast to run; requires zero table statistics; always eliminates obvious blunders (like Cartesian products or late filters).
* **Cons:** **Data-blind.** A fixed rule cannot tell whether `city = 'Kanpur'` matches 5 rows or 5,000,000 rows, nor can it choose between an Index Scan and a Seq Scan. That is why modern databases use **RBO first, then CBO**.

---

## 3. Query Rewriting

Before or during logical optimization, the **Query Rewriter** simplifies the SQL/AST into a cleaner, canonical form that exposes more optimization opportunities.

### Common Query Rewriting Techniques
1. **Constant Folding & Simplification:**
   * Evaluates constant expressions once at compile time.
   * Example: `WHERE price > 100 * 12` $\rightarrow$ `WHERE price > 1200`.
   * Example: `WHERE x = 5 AND 1 = 0` $\rightarrow$ Immediately returns empty set without scanning any table!
2. **Subquery Unnesting (Flattening):**
   * Rewrites slow correlated subqueries (`IN`, `EXISTS`) into fast **`JOIN`s** or **Semi-Joins**, allowing the optimizer to use Hash Joins or Sort-Merge Joins.
   * Example:
     ```sql
     -- Before (Subquery)
     SELECT name FROM customers
     WHERE customer_id IN (SELECT customer_id FROM orders);

     -- After (True Semi-Join / deduplicate inner orders, NOT outer c.name!)
     -- Note: `SELECT DISTINCT c.name` would wrongly collapse two different
     -- customers who happen to share the same name.
     SELECT c.name FROM customers c
     JOIN (SELECT DISTINCT customer_id FROM orders) o
       ON c.customer_id = o.customer_id;
     ```
3. **Eliminating Redundant Predicates & Joins:**
   * Drops tautologies (`WHERE 1 = 1`), duplicate conditions (`x > 5 AND x > 10` $\rightarrow$ `x > 10`), and unused `LEFT JOIN`s whose columns are never referenced.
4. **View Merging:**
   * Replaces a `VIEW` reference with its underlying query so outer `WHERE` filters can be pushed *inside* the view.

---

## 4. Predicate Pushdown (Selection Pushdown)

**Predicate Pushdown** is the single most impactful heuristic in query optimization: **push `WHERE` filters ($\sigma$) as far down the query tree (as close to the base tables) as possible.**

### Why It Works
* Filtering **before** a `JOIN` dramatically shrinks the number of rows entering the join.
* If `customers` has $100{,}000$ rows and `orders` has $1{,}000{,}000$ rows, joining first compares millions of pairs. Pushing `city = 'Kanpur'` (say, 500 customers) and `total_amount > 5000` (say, 20,000 orders) down first shrinks the join inputs by **over 98%**!
* Pushing predicates down to base tables also unlocks **Index Scans** on those tables.

### Algebraic Rule
If predicate $p_1$ references **only** attributes of $R$, and $p_2$ references **only** attributes of $S$:

$$\sigma_{p_1 \land p_2}(R \bowtie S) \equiv \sigma_{p_1}(R) \bowtie \sigma_{p_2}(S)$$

> [!warning] When Predicate Pushdown Is NOT Allowed
> You must be careful with **`OUTER JOIN`s** and **`LIMIT`/`GROUP BY`**:
> * Pushing a `WHERE` filter on the nullable side of a `LEFT JOIN` down into the right table can change the result (turning a `LEFT JOIN` into an `INNER JOIN`).
> * Filters on aggregate results (`HAVING SUM(total_amount) > 10000`) cannot be pushed below `GROUP BY`.

---

## 5. Projection Pushdown

**Projection Pushdown** pushes `SELECT` column lists ($\pi$) as far down the query tree as possible—**discarding unneeded columns early**, while keeping only:
1. Columns needed in the final `SELECT` output, AND
2. Columns needed by upstream operators (such as `JOIN` keys, `WHERE` filters, or `ORDER BY`).

### Why It Works
* Real-world tables often have 30–50 wide columns (`address`, `notes`, `json_payload`, etc.).
* Dropping unneeded columns early makes every intermediate tuple **much narrower** $\implies$ more tuples fit in RAM, fewer disk spills during Hash/Sort-Merge Joins, and less network/CPU copying.
* In **columnar databases** (ClickHouse, BigQuery, Redshift, Parquet), Projection Pushdown avoids reading unneeded columns from disk altogether!

### Before vs. After: Applying Both Pushdowns to Our Running Query

**Before (Naive Logical Plan from Chapter 1):**
```text
        π (c.name, o.total_amount)
                    │
        σ (c.city='Kanpur' ∧ o.total_amount>5000)
                    │
        ⋈ (c.customer_id = o.customer_id)
           /                       \
     customers                   orders
  (all rows, all cols)      (all rows, all cols)
```

**After (Predicate Pushdown + Projection Pushdown):**
```text
        π (c.name, o.total_amount)
                    │
        ⋈ (c.customer_id = o.customer_id)
           /                       \
  π (customer_id, name)     π (customer_id, total_amount)
           │                         │
  σ (city = 'Kanpur')       σ (total_amount > 5000)
           │                         │
       customers                   orders
```

Notice how `customer_id` is **kept** in both lower projections even though it's not in the final `SELECT`—because the `JOIN` above still needs it!

---

## Quick-Reference Cheat Sheet

| Technique | Core Idea | Primary Benefit |
| :--- | :--- | :--- |
| **Rule-Based Optimization** | Applies fixed algebraic equivalence rules | Fast, stats-free cleanup of naive plans |
| **Query Rewriting** | Constant folding, subquery unnesting, view merging | Simplifies SQL and unlocks join optimizations |
| **Predicate Pushdown ($\sigma$)** | Move `WHERE` filters down to base tables | Shrinks **row count** before joins + enables indexes |
| **Projection Pushdown ($\pi$)** | Move `SELECT` columns down to base tables | Shrinks **tuple width** (memory/I/O savings) |

---

**Previous Chapter:** [[01 - Query Processing Architecture & Query Plans]]
**Next Chapter:** [[03 - Cost Based Optimization & Statistics]] *(how the optimizer uses table statistics, histograms, and cost formulas to pick the winning physical plan).*

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[03 - Relational Algebra]] — Formal relational algebra equivalence rules
- [[04 - Subqueries & Predicate Operators]] — Subquery unnesting (IN/EXISTS -> Semi-Joins)
- [[06 - Views & Procedural SQL Objects]] — View expansion and view merging
<!-- DBMS-LINKS-END -->
