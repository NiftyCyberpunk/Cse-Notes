# NoSQL Foundations & Core Data Models

> [!abstract] Chapter Goal
> Understand **why NoSQL databases emerged** alongside relational databases, compare **BASE** vs. **ACID**, and master the **four core NoSQL data models**—**Key-Value**, **Document**, **Column-Family**, and **Graph**—so you know which model fits which workload.

> [!info] E-Commerce Platform Scenario (Chapters 1–4)
> Our relational SQL database (`orders`, `payments`) is rock-solid, but new e-commerce features are pushing it past its sweet spot:
> 1. **User Sessions & Shopping Carts:** Need sub-millisecond reads/writes with automatic expiration.
> 2. **Product Catalog:** Laptops have `ram_gb` and `cpu`; T-shirts have `size` and `fabric`—a rigid SQL table ends up with hundreds of `NULL` columns.
> 3. **Clickstream & User Activity Logs:** Millions of events per minute (`page_view`, `add_to_cart`) requiring massive write throughput.
> 4. **"Customers Also Bought" Recommendations:** Traversing multi-hop relationships (`User → Bought → Product ← Bought ← Other Users → Bought → Product`) requires painful, slow SQL self-joins.
>
> In this chapter, we map each of these four features to its ideal **NoSQL data model**.

---

## 1. Introduction to NoSQL

**NoSQL** (*"Not Only SQL"*) refers to a family of non-relational database systems designed to handle **massive horizontal scale**, **unstructured or rapidly evolving schemas**, and **specialized access patterns** where traditional row-oriented relational tables struggle.

### Why NoSQL Emerged
1. **Horizontal Scalability by Design:** Traditional RDBMSs were built for a single server (vertical scaling) and complex joins. NoSQL databases were designed from day one to **shard and replicate across commodity servers** (using consistent hashing, leaderless replication, etc.).
2. **Flexible Schemas (Schema-on-Read):** Instead of running blocking `ALTER TABLE` migrations every time a product attribute changes, NoSQL lets each record carry its own structure.
3. **Impedance Mismatch:** Modern applications work with nested JSON objects in memory; flattening them into 6 normalized SQL tables and joining them back on every read adds friction for aggregate-oriented data.

### ACID vs. BASE
Many distributed NoSQL systems trade strict **ACID** guarantees for **BASE** (especially in AP systems under the CAP Theorem):

| Property                     | Meaning                                                                                                   |
| :--------------------------- | :-------------------------------------------------------------------------------------------------------- |
| **BA — Basically Available** | The system guarantees availability (responds to requests even during partial node failures).              |
| **S — Soft State**           | The state of the system may change over time even without new input (as replicas sync in the background). |
| **E — Eventual Consistency** | Given enough time without new writes, all replicas will converge to the same value.                       |

*(Note: Modern NoSQL engines like MongoDB and DynamoDB now also support multi-document ACID transactions when needed!)*

---

## 2. Key-Value Databases

The simplest and fastest NoSQL model: a giant, distributed **hash map** storing opaque values indexed by a unique **Key**.

```text
Key                        Value (Opaque Blob / String / JSON)
─────────────────────────  ────────────────────────────────────────────────────────
"session:u_101"        ──► { "user_id": 101, "role": "customer", "expires": 3600 }
"cart:u_101"           ──► [ { "sku": "LAPTOP-9", "qty": 1 }, { "sku": "MOUSE-2", "qty": 2 } ]
```

* **Core Operations:** `GET(key)`, `PUT(key, value)`, `DELETE(key)` in **$O(1)$** time.
* **Strengths:**
  * Ultra-low latency (often sub-millisecond when in-memory).
  * Trivially sharded across hundreds of nodes via **Consistent Hashing** on the key.
* **Limitations:**
  * **No rich querying by value:** You cannot easily run `WHERE qty > 2` without scanning every key or maintaining manual secondary indexes.
* **E-Commerce Fit:** **User sessions**, **shopping carts**, **API rate limiting**, and **hot product caching**.
* **Popular Engines:** **Redis**, **Amazon DynamoDB**, **Memcached**, **RocksDB**.

---

## 3. Document Databases

Store data as self-describing, nested **Documents** (typically **JSON** or binary **BSON**), grouped into **Collections** (analogous to tables). Unlike Key-Value stores, the database **understands the internal structure** of the document, allowing you to index and query fields *inside* the JSON.

```json
// Document 1 (Laptop)
{
  "_id": "prod_501",
  "category": "Electronics",
  "name": "ProBook 14",
  "price": 1200,
  "specs": { "cpu": "M4", "ram_gb": 16, "ssd_gb": 512 }
}

// Document 2 (T-Shirt — completely different attributes in the same collection!)
{
  "_id": "prod_502",
  "category": "Apparel",
  "name": "Cotton Tee",
  "price": 25,
  "sizes": ["S", "M", "L", "XL"],
  "fabric": "100% Organic Cotton"
}
```

* **Core Design Principle — Embedding vs. Referencing:**
  * **Embed (Denormalize):** Nest related data (like `specs` or `reviews` preview) inside the same document so a single disk read fetches the entire object—**zero `JOIN`s!**
  * **Reference:** Store an `_id` link when sub-data grows unbounded (e.g., millions of reviews) or is shared across many documents.
* **Strengths:**
  * Natural fit for JSON APIs and agile, evolving schemas.
  * Supports rich secondary indexes, range queries, and aggregation pipelines.
* **Limitations:**
  * Complex many-to-many joins across collections are much slower than in SQL.
* **E-Commerce Fit:** **Product catalogs**, **user profiles**, **content management (CMS)**, and **order snapshots**.
* **Popular Engines:** **MongoDB**, **CouchDB**, **Amazon DocumentDB**, **Firestore**.

---

## 4. Column-Family Databases (Wide-Column Stores)

Store data in **tables of rows**, where each row is identified by a **Row Key** and contains **dynamic sets of columns** grouped into **Column Families**. Unlike SQL, **different rows in the same table do not need to have the same columns**.

*(Note: Do not confuse Wide-Column OLTP stores like Cassandra with pure Columnar OLAP warehouses like ClickHouse/BigQuery—though both optimize column-grouped storage!)*

```text
Row Key (Partition Key + Clustering Key)   Columns (Dynamic per row!)
────────────────────────────────────────   ──────────────────────────────────────────────────
"user_101 : 2026-12-26T10:01:00Z"      ──► event="page_view" | sku="prod_501" | device="iOS"
"user_101 : 2026-12-26T10:02:15Z"      ──► event="add_cart"  | sku="prod_501" | qty=1
```

* **How They Achieve Massive Write Speed (LSM-Trees):**
  * Instead of random in-place B+ Tree updates on disk, engines like Cassandra append writes sequentially to an in-memory **MemTable** + Commit Log, and flush sorted **SSTables** to disk in the background (**Log-Structured Merge-Tree**).
* **Strengths:**
  * **Extreme write throughput** (millions of writes/sec) and seamless linear horizontal scaling.
  * Built for time-series and range scans ordered by a clustering key (e.g., all events for `user_101` in the last 24 hours).
* **Limitations:**
  * **Query-Driven Modeling:** You must design tables specifically around your `WHERE` queries—ad-hoc queries and `JOIN`s are not supported.
* **E-Commerce Fit:** **Clickstream & activity logs**, **IoT/sensor telemetry**, **time-series metrics**, and **messaging histories**.
* **Popular Engines:** **Apache Cassandra**, **ScyllaDB**, **Apache HBase**, **Google Bigtable**.

---

## 5. Graph Databases

Built specifically to store and traverse **highly connected data** as **Nodes (Vertices)**, **Edges (Relationships)**, and **Properties (Key-Value pairs on nodes/edges)**.

```text
(User: Alice) ──[:BOUGHT]──► (Product: Laptop) ◄──[:BOUGHT]── (User: Bob)
                                                                   │
                                                              [:BOUGHT]
                                                                   ▼
                                                           (Product: USB-C Hub)
```

* **Secret Weapon — Index-Free Adjacency:**
  * In SQL, a 4-hop recommendation query requires 4 massive `JOIN`s (exponentially slower as tables grow).
  * In a Graph DB, every node stores **direct physical pointers** to its neighboring edges/nodes. Traversing a relationship takes **$O(1)$** time regardless of whether the database has 1,000 or 1 billion nodes!
* **Strengths:**
  * Lightning-fast multi-hop traversals, shortest-path queries, and pattern matching (using query languages like **Cypher** or **Gremlin**).
* **Limitations:**
  * Hard to shard horizontally (cutting a densely connected graph across servers causes expensive cross-network hops).
  * Overkill for simple tabular/transactional CRUD.
* **E-Commerce Fit:** **"Customers Also Bought" recommendations**, **fraud-ring detection** (shared credit cards/IPs/addresses), and **supply-chain routing**.
* **Popular Engines:** **Neo4j**, **Amazon Neptune**, **JanusGraph**, **ArangoDB**.

---

## Master Comparison of the 4 NoSQL Data Models

| Model             | Data Unit                 | Primary Strength                              | Main Limitation                    | E-Commerce Use Case           | Top Engines                |
| :---------------- | :------------------------ | :-------------------------------------------- | :--------------------------------- | :---------------------------- | :------------------------- |
| **Key-Value**     | `Key → Value`             | Sub-ms $O(1)$ lookups & easy sharding         | No queries on value fields         | Sessions, carts, caching      | Redis, DynamoDB            |
| **Document**      | JSON / BSON docs          | Flexible schema, nested objects, rich queries | Weak cross-collection joins        | Product catalog, CMS          | MongoDB, CouchDB           |
| **Column-Family** | Row Key → Dynamic Columns | Extreme write throughput (LSM-Tree) & scale   | No joins; rigid query-first schema | Clickstream logs, time-series | Cassandra, HBase, Bigtable |
| **Graph**         | Nodes + Edges             | $O(1)$ multi-hop relationship traversals      | Hard to shard horizontally         | Recommendations, fraud rings  | Neo4j, Amazon Neptune      |

---

## Quick-Reference Cheat Sheet

| Concept           | Core Takeaway                                                                                               |
| :---------------- | :---------------------------------------------------------------------------------------------------------- |
| **NoSQL**         | Non-relational databases optimized for horizontal scale, flexible schemas, and specialized access patterns. |
| **BASE**          | **B**asically **A**vailable, **S**oft state, **E**ventual consistency.                                      |
| **Key-Value**     | Distributed hash map; fastest $O(1)$ access by key.                                                         |
| **Document**      | Nested JSON/BSON; embed data to avoid joins.                                                                |
| **Column-Family** | Wide-column rows backed by LSM-Trees; unbeatable for write-heavy logs/time-series.                          |
| **Graph**         | Nodes & edges with **Index-Free Adjacency**; unbeatable for multi-hop traversals.                           |

---

**Next Chapter:** [[02 - Document & Search Engine Internals]] *(deep dive into MongoDB Architecture and Elasticsearch Fundamentals for our e-commerce catalog and search bar).*

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[02 - Types of Databases]] — High-level database model comparison
- [[01 - Data Models]] — Overview of data modeling paradigms
- [[04 - Higher Normal Forms & Denormalization]] — Controlled denormalization & embedding
- [[02 - Index Data Structures]] — B+ Trees vs. LSM-Trees for write-heavy workloads
- [[03 - Partitioning & Sharding]] — Consistent hashing across NoSQL nodes
- [[04 - Distributed Consistency, Transactions & Systems]] — CAP Theorem, CP vs. AP & Eventual Consistency
<!-- DBMS-LINKS-END -->
