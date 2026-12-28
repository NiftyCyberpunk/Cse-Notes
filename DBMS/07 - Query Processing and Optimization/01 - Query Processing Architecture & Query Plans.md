# Chapter 1: Query Processing Architecture & Query Plans

> [!abstract] Chapter Goal
> Trace the front-end journey of a SQL query inside a DBMS—from a raw text string, through syntax/semantic checks and translation into relational algebra, to a **Logical** and **Physical Query Plan**.

> [!info] Running Example Query (Chapters 1–4)
> Throughout this unit, we will trace the following multi-table query:
> ```sql
> SELECT c.name, o.total_amount
> FROM customers c
> JOIN orders o ON c.customer_id = o.customer_id
> WHERE c.city = 'Kanpur' AND o.total_amount > 5000;
> ```

---

## 1. SQL Query Processing Architecture

SQL is a **declarative language**: you tell the database *what* data you want, not *how* to fetch it. **Query Processing** is the multi-stage pipeline that turns declarative SQL into a fast, step-by-step procedural execution strategy.

### The 5-Stage End-to-End Pipeline

```text
Raw SQL String
      │
      ▼
1. Parser & Validator   ──► Checks syntax (grammar) & semantics (System Catalog)
      │                     Outputs: Parse Tree / Abstract Syntax Tree (AST)
      ▼
2. Query Translator     ──► Converts AST into Relational Algebra
      │                     Outputs: Initial Logical Query Plan
      ▼
3. Query Optimizer      ──► Rewrites tree (Rules) + picks cheapest algorithms (Cost)
      │                     Outputs: Optimal Physical Query Plan
      ▼
4. Query Executor       ──► Runs physical operators (Scans, Joins, Sorts) on Storage Engine
      │
      ▼
   Result Set
```

### Role of the System Catalog (Data Dictionary)
Every stage consults the **System Catalog**—internal metadata tables storing:
* **Schema Metadata:** Table names, column names, data types, constraints, and user permissions.
* **Physical Metadata:** Available indexes, file organization, and storage locations.
* **Statistical Metadata:** Row counts, distinct values, and histograms (used heavily in [[03 - Cost Based Optimization & Statistics]]).

---

## 2. Parsing and Validation

Before the database can optimize or run a query, it must verify that the SQL string is both **grammatically valid** and **meaningfully valid** against the current schema.

### Step 1: Lexical Analysis (Tokenizing)
* The **Lexer (Scanner)** breaks the raw SQL string into a stream of **tokens** (keywords like `SELECT`, `FROM`, identifiers like `customers`, operators like `>`, and literals like `'Kanpur'`).

### Step 2: Syntax Analysis (Parsing)
* The **Parser** checks whether the token stream obeys the SQL grammar rules.
* If valid, it builds a **Parse Tree** (or **Abstract Syntax Tree / AST**).
* If invalid (e.g., `SELCT * FORM orders` or a missing `ON` clause), it immediately aborts with a **Syntax Error**.

### Step 3: Semantic Analysis (Validation)
The **Validator (Binder / Analyzer)** checks the AST against the **System Catalog**:
1. **Existence Check:** Do `customers` and `orders` exist? Do `name`, `total_amount`, `customer_id`, and `city` exist in those tables?
2. **Ambiguity Check:** If both tables have a `created_at` column and the query says `SELECT created_at` without a table alias, raise an ambiguity error.
3. **Type Checking:** Can `o.total_amount` (numeric) be compared with `5000` (integer)? Is `c.city` a string compatible with `'Kanpur'`?
4. **Authorization Check:** Does the current user have `SELECT` privileges on both tables?
5. **View Expansion:** If the query references a `VIEW`, the validator replaces the view name with its underlying `SELECT` definition.

> [!warning] Syntax Error vs. Semantic Error
> * **Syntax Error (Parser):** Violates SQL grammar (`SELECT FROM orders WHERE;`).
> * **Semantic Error (Validator):** Valid grammar, but invalid meaning (`SELECT nonexistent_col FROM orders;` or `WHERE total_amount = 'hello'`).

---

## 3. Query Translation

Once validated, the **Query Translator** converts the AST into an internal representation based on **Relational Algebra**—a formal mathematical language of set/bag operators.

### Core Relational Algebra Operators

| SQL Clause | Relational Algebra Operator | Symbol | Meaning |
| :--- | :--- | :---: | :--- |
| `WHERE` | **Selection** | $\sigma_{p}(R)$ | Filters rows satisfying predicate $p$ |
| `SELECT` | **Projection** | $\pi_{A}(R)$ | Keeps only specified columns $A$ |
| `JOIN ... ON` | **Theta / Equi-Join** | $R \bowtie_{\theta} S$ | Combines matching rows from $R$ and $S$ |
| `FROM R, S` | **Cartesian Product** | $R \times S$ | Pairs every row of $R$ with every row of $S$ |
| `GROUP BY` | **Grouping / Aggregation** | $\gamma_{G, F}(R)$ | Groups by $G$ and computes aggregates $F$ |
| `ORDER BY` | **Sorting** | $\tau_{A}(R)$ | Sorts rows by attribute(s) $A$ |

> [!example] Translating Our Running Query
> **SQL:**
> ```sql
> SELECT c.name, o.total_amount
> FROM customers c
> JOIN orders o ON c.customer_id = o.customer_id
> WHERE c.city = 'Kanpur' AND o.total_amount > 5000;
> ```
>
> **Initial Relational Algebra Expression:**
> $$\pi_{c.\text{name},\; o.\text{total\_amount}} \Big( \sigma_{c.\text{city} = \text{'Kanpur'} \;\land\; o.\text{total\_amount} > 5000} \big( \text{customers} \bowtie_{c.\text{customer\_id} = o.\text{customer\_id}} \text{orders} \big) \Big)$$
>
> Notice how this naive translation **joins the entire `customers` and `orders` tables first**, and only filters the rows *afterward*! Fixing that inefficiency is the exact job of [[02 - Logical Optimization & Query Rewriting]].

---

## 4. Query Plan (Logical vs. Physical)

A **Query Plan** (or **Query Evaluation Plan**) is a tree structure representing the exact sequence of operations needed to compute a query. Data flows **bottom-up** from the base tables (leaves) to the final result (root).

Databases distinguish sharply between two types of plans:

### 1. Logical Query Plan
* A tree of **Relational Algebra operators** ($\pi, \sigma, \bowtie$).
* Specifies **WHAT** operations to perform and in **what order**, without specifying *how* each operator is implemented.
* **Example:** "Join `customers` and `orders`, then filter, then project."

```text
        π (c.name, o.total_amount)
                    │
        σ (c.city='Kanpur' ∧ o.total_amount>5000)
                    │
        ⋈ (c.customer_id = o.customer_id)
           /                       \
     customers                   orders
```

### 2. Physical Query Plan
* Produced by the **Optimizer** after annotating every node in the logical plan with a **specific physical algorithm** and **access path**.
* Specifies **HOW** each operation will actually execute on disk and in RAM.
* **Example:** "Use an **Index Scan** on `customers(city)`, use a **Seq Scan** on `orders` with filter `total_amount > 5000`, and combine them using a **Hash Join**."

```text
        Project (c.name, o.total_amount)
                    │
        Hash Join (c.customer_id = o.customer_id)
           /                       \
  Index Scan on customers      Seq Scan on orders
  (city = 'Kanpur')            (Filter: total_amount > 5000)
```

### Logical Plan vs. Physical Plan Comparison

| Feature | Logical Query Plan | Physical Query Plan |
| :--- | :--- | :--- |
| **Abstraction Level** | High-level (Relational Algebra) | Low-level (Executable algorithms) |
| **Specifies Access Paths?** | No (just table names) | **Yes** (`Index Scan`, `Seq Scan`, `Bitmap Scan`) |
| **Specifies Join Algorithms?** | No (just $\bowtie$) | **Yes** (`Hash Join`, `Nested Loop`, `Sort-Merge`) |
| **Created By** | Query Translator & Logical Optimizer | Cost-Based Optimizer |
| **Executable Directly?** | No | **Yes** (passed to Query Executor) |

---

## Quick-Reference Cheat Sheet

| Stage | Input | Output | Key Responsibility |
| :--- | :--- | :--- | :--- |
| **Parser** | Raw SQL text | Parse Tree (AST) | Tokenizing & checking SQL grammar |
| **Validator** | Parse Tree (AST) | Validated AST | Checking tables, columns, types, permissions via System Catalog |
| **Translator** | Validated AST | Logical Query Plan | Converting SQL into Relational Algebra tree ($\sigma, \pi, \bowtie$) |
| **Optimizer** | Logical Plan | Physical Query Plan | Rewriting tree + choosing best scan/join algorithms |
| **Executor** | Physical Plan | Result Tuples | Executing operators bottom-up against storage engine |

---

**Next Chapter:** [[02 - Logical Optimization & Query Rewriting]] *(Rule-Based Optimization, Predicate Pushdown, Projection Pushdown, and algebraic query rewriting).*

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[03 - Relational Algebra]] — Algebraic operators used in logical query trees
- [[01 - SQL Basics, DDL, Constraints & DML]] — Declarative SQL parsed into ASTs
- [[04 - Execution Plans & Performance Trade-offs]] — Inspecting physical plans with EXPLAIN ANALYZE
- [[04 - InnoDB Storage Engine Internals]] — InnoDB transactional Data Dictionary (System Catalog)
<!-- DBMS-LINKS-END -->
