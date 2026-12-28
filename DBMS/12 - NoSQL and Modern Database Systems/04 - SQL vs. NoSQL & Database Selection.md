# SQL vs. NoSQL & Database Selection

> [!abstract] Chapter Goal
> Synthesize everything from Chapters 1–3 and your relational DBMS units into a practical **SQL vs. NoSQL** engineering framework—knowing **when to choose SQL**, **when to choose NoSQL**, how modern systems blur the line, and how production backends combine both via **Polyglot Persistence**.

> [!info] E-Commerce Platform Scenario (Stage 4 — Final Architecture)
> Over the last three chapters, we added **MongoDB** (catalog), **Elasticsearch** (search), and **Redis** (carts, rate limiting, leaderboards).
> **The Big Architectural Question:** *Should we migrate our core `orders`, `payments`, and `inventory` tables out of PostgreSQL into NoSQL too?*
> **Short Answer: Absolutely NOT!** In this chapter, we break down *why*—and finalize our complete production database architecture.

---

## 1. SQL vs. NoSQL: Architectural Comparison

Rather than treating SQL and NoSQL as rivals, view them as **different optimizations** for different access patterns and trade-offs.

| Dimension | SQL (Relational / RDBMS) | NoSQL (Non-Relational) |
| :--- | :--- | :--- |
| **Data Model** | Normalized tables (rows & fixed columns) with Foreign Keys | Key-Value, Document (JSON/BSON), Wide-Column, or Graph |
| **Schema** | **Schema-on-Write** (strict, enforced by DB before insert) | **Schema-on-Read** (flexible, dynamic per record/document) |
| **Transactions & Consistency** | **Strict ACID** by default (strong consistency, multi-table rollbacks) | Historically **BASE** (eventual consistency); modern engines offer tunable consistency / limited ACID |
| **Joins & Ad-Hoc Queries** | **First-class SQL `JOIN`s**, subqueries, window functions, and query optimizer | Avoided or limited; data is **denormalized / embedded** around specific access patterns |
| **Scaling Model** | Primarily **Vertical** (bigger CPU/RAM/SSD) + Read Replicas; sharding is manual (unless using NewSQL) | Built for **Horizontal Scaling** (auto-sharding, consistent hashing, multi-node clusters) |
| **Typical Storage Engine** | B+ Tree pages (InnoDB, PostgreSQL heap) | LSM-Trees (Cassandra), WiredTiger (MongoDB), In-Memory (Redis), Inverted Index (Elasticsearch) |
| **Examples** | PostgreSQL, MySQL, Oracle, SQL Server | Redis, MongoDB, Cassandra, DynamoDB, Elasticsearch, Neo4j |

> [!tip] The Line Is Blurring in Modern Databases!
> * **SQL is absorbing NoSQL strengths:** PostgreSQL's `JSONB` with GIN indexes handles semi-structured documents effortlessly, and **Distributed SQL (NewSQL)** engines like **CockroachDB** and **Google Spanner** give you horizontal sharding *with* full SQL and ACID!
> * **NoSQL is absorbing SQL strengths:** MongoDB and DynamoDB now support multi-document ACID transactions, and many NoSQL engines offer SQL-like query languages.

---

## 2. When to Use SQL vs. NoSQL

Use this decision checklist during system design interviews or real-world architecture reviews:

### Choose SQL (Relational) When:
1. **Strict ACID & Data Integrity Are Non-Negotiable:** Financial ledgers, payments, bank transfers, order checkouts, and inventory counts where losing a row or double-spending is unacceptable.
2. **Data Is Highly Relational & Structured:** Clear entities (`users`, `orders`, `order_items`, `payments`) with strict foreign-key constraints.
3. **Unpredictable / Complex Ad-Hoc Queries:** You need to slice and dice data in new ways (`JOIN`, `GROUP BY`, `HAVING`, window functions) without redesigning your tables every time.
4. **Default Starting Point:** If you are building a new startup or MVP and aren't sure yet, **start with PostgreSQL**—it handles 95% of workloads cleanly until you hit a proven, specific bottleneck!

### Choose NoSQL When:
1. **Extreme Horizontal Write Scale:** Millions of writes/sec (clickstreams, IoT telemetry, chat messages) where a single SQL primary cannot keep up $\implies$ **Cassandra / DynamoDB**.
2. **Rapidly Evolving / Polymorphic Schemas:** Every item has completely different nested attributes (product catalogs, CMS articles) $\implies$ **MongoDB**.
3. **Sub-Millisecond Latency & Ephemeral State:** Caching, sessions, rate limiters, real-time leaderboards $\implies$ **Redis**.
4. **Specialized Access Patterns:**
   * Full-text, typo-tolerant ranked search $\implies$ **Elasticsearch**.
   * Deep multi-hop relationship traversals (recommendations, fraud rings) $\implies$ **Neo4j**.

> [!warning] Common Architectural Anti-Patterns
> * **"We need NoSQL for scale!"** A single well-indexed PostgreSQL server with Connection Pooling and Read Replicas easily handles **tens of thousands of queries per second** and terabytes of data. Don't adopt distributed NoSQL complexity prematurely!
> * **"Let's put everything in 1 NoSQL store."** Trying to build complex multi-table financial reporting on Cassandra or Redis leads to painful application-side joins and data inconsistency bugs.

---

## 3. Polyglot Persistence (Our Final E-Commerce Architecture)

In real-world, large-scale engineering, you rarely pick *only* SQL or *only* NoSQL. Instead, you practice **Polyglot Persistence**—using **the right database engine for each specific microservice/workload**.

```text
                         ┌──────────────────────────────┐
                         │      E-Commerce Backend      │
                         │        (API Gateway)         │
                         └─┬────┬───────┬──────┬──────┬─┘
                           │    │       │      │      │
          ┌────────────────┘    │       │      │      └────────────────┐
          ▼                     ▼       ▼      ▼                       ▼
   ┌─────────────┐       ┌─────────┐ ┌─────┐ ┌───────────┐      ┌───────────┐
   │ PostgreSQL  │       │ MongoDB │ │Redis│ │Elastic-   │      │ Cassandra │
   │   (SQL)     │       │(Document│ │(K-V)│ │search     │      │(Wide-Col) │
   ├─────────────┤       ├─────────┤ ├─────┤ ├───────────┤      ├───────────┤
   │ • Orders    │       │• Product│ │•Cart│ │• Full-Text│      │• Click-   │
   │ • Payments  │       │  Catalog│ │•Rate│ │  Product  │      │  stream   │
   │ • Inventory │       │  Specs  │ │Limit│ │  Search   │      │  Logs     │
   │ (Strict ACID│       │(Flexible│ │(<1ms│ │(Inverted  │      │(High Write│
   │  & Joins)   │       │  JSON)  │ │ RAM)│ │  Index)   │      │ LSM-Tree) │
   └─────────────┘       └─────────┘ └─────┘ └───────────┘      └───────────┘
```
*(Optional 6th store: **Neo4j** for real-time "Customers Also Bought" & fraud-ring graph analysis!)*

### Why This Architecture Wins
* **Core Money Path (`orders`, `payments`, `inventory`) stays in PostgreSQL:** Strict ACID, foreign keys, PITR backups, and zero double-selling.
* **Catalog (`MongoDB`) + Search (`Elasticsearch`):** Flexible product attributes synced asynchronously to Elasticsearch for instant, typo-tolerant search.
* **Hot Edge (`Redis`):** Absorbs 90%+ of repetitive read/session/cart/rate-limit load in RAM before it ever touches disk-backed databases.

---

## Master Unit Cheat Sheet (Chapters 1–4)

| Chapter | Core Concepts | Key Takeaway |
| :--- | :--- | :--- |
| **Ch. 1: NoSQL Foundations** | BASE vs. ACID, Key-Value, Document, Column-Family, Graph | Each of the 4 NoSQL models optimizes a distinct access pattern ($O(1)$ KV, nested JSON, LSM writes, $O(1)$ graph hops). |
| **Ch. 2: Document & Search** | MongoDB (WiredTiger, Replica Sets, Sharding), Elasticsearch (Inverted Index, Analyzers, BM25) | MongoDB stores flexible operational JSON; Elasticsearch powers NRT full-text search & relevance ranking. |
| **Ch. 3: Redis Internals** | Single-Threaded Event Loop, Data Structures, RDB/AOF, Sentinel/Cluster, `MULTI`/`EXEC`/`WATCH` | Pure RAM + single thread = 100k+ ops/sec; use RDB+AOF for durability and Lua scripts for complex atomicity. |
| **Ch. 4: SQL vs. NoSQL** | SQL vs. NoSQL Trade-Offs, Decision Checklist, Polyglot Persistence | Default to **SQL** for relational/ACID data; add specialized **NoSQL** stores only when specific scale or access patterns demand them. |

---

**Previous Chapter:** [[03 - Redis Internals & Distributed Architecture]]
**Unit Complete!** Return to [[01 - NoSQL Foundations & Core Data Models]] for revision.

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[02 - Types of Databases]] — Relational vs. NoSQL model summary
- [[04 - Higher Normal Forms & Denormalization]] — When relational schemas stay normalized vs. denormalized
- [[04 - Distributed Consistency, Transactions & Systems]] — NewSQL (CockroachDB/Spanner) combining SQL + horizontal scale
<!-- DBMS-LINKS-END -->
