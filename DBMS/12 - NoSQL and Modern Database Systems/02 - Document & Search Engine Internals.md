# Document & Search Engine Internals

> [!abstract] Chapter Goal
> Go under the hood of the two most widely used JSON-oriented, disk-backed engines in modern backends: **MongoDB** (for flexible operational storage of our product catalog) and **Elasticsearch** (for blazing-fast, typo-tolerant full-text search and faceted filtering).

> [!info] E-Commerce Platform Scenario (Stage 2)
> In [[01 - NoSQL Foundations & Core Data Models]], we mapped our heterogeneous **Product Catalog** to a Document Database.
> 1. We store 5 million diverse products (laptops, apparel, furniture) in **MongoDB** so every category can carry its own nested `specs` without rigid `ALTER TABLE` migrations.
> 2. When a shopper types *"wireles nois cancel headfones"* into our search bar, standard SQL `LIKE '%...%'` or MongoDB regex scans are way too slow and fail on typos—so we sync our catalog into **Elasticsearch** for instant, ranked full-text search!

---

## 1. MongoDB Architecture

**MongoDB** is the flagship **Document Database**. It stores JSON-like objects as **BSON (Binary JSON)**—which adds rich binary types (`ObjectId`, `Date`, `Int64`, `Decimal128`) and length prefixes so the engine can skip over fields during traversal without parsing the entire document.

### Core Storage Engine: WiredTiger
Since MongoDB 3.2, **WiredTiger** is the default storage engine:
* **Document-Level Concurrency (MVCC):** Multiple clients can modify *different* documents in the same collection simultaneously without blocking each other.
* **B+ Tree Indexes & Compression:** Uses B-Tree/B+ Tree structures for `_id` and secondary indexes, plus **Snappy / Zstd** block compression to shrink disk usage and RAM footprint.
* **Write-Ahead Logging (Journal) + Checkpoints:** Writes go to an in-memory cache and an append-only **Journal** (WAL), with fuzzy checkpoints flushing dirty pages to disk every 60 seconds for crash recovery.

### High Availability: Replica Sets
A MongoDB **Replica Set** is a group of `mongod` nodes maintaining the exact same dataset (typically 3 nodes: **1 Primary + 2 Secondaries**).

```text
                  Writes (Default)
   App Server ──────────────────────► ┌────────────┐
                                      │  PRIMARY   │
                                      └─────┬──────┘
                                            │ Streams Oplog (Operations Log)
                              ┌─────────────┴─────────────┐
                              ▼                           ▼
                       ┌────────────┐              ┌────────────┐
                       │ SECONDARY 1│              │ SECONDARY 2│
                       └────────────┘              └────────────┘
```

* **Oplog (Operations Log):** A capped, idempotent collection on the Primary recording every write; Secondaries continuously tail and replay the Oplog asynchronously.
* **Automatic Failover:** If the Primary goes down, the remaining nodes hold a **Raft-like majority election** to promote a Secondary to Primary within seconds.

### Horizontal Scaling: Sharded Cluster Architecture
When a single Replica Set outgrows disk or write capacity, MongoDB scales horizontally using three components:

```text
                       ┌────────────────────────┐
                       │    Application Tier    │
                       └───────────┬────────────┘
                                   │
                                   ▼
                       ┌────────────────────────┐      Metadata Lookup
                       │   mongos (Query Router)│◄──────────────────────► ┌────────────────┐
                       └─────┬────────────┬─────┘                         │ Config Servers │
                             │            │                               │ (Replica Set)  │
               Shard Key     ▼            ▼                               └────────────────┘
                     ┌──────────────┐ ┌──────────────┐
                     │   Shard 1    │ │   Shard 2    │
                     │ (Replica Set)│ │ (Replica Set)│
                     └──────────────┘ └──────────────┘
```

1. **`mongos` (Query Router):** Stateless router that intercepts client queries, checks routing metadata, and forwards requests to the right shard(s) (or performs scatter-gather if the shard key isn't in the query).
2. **Config Servers:** A dedicated Replica Set storing the **cluster metadata**—mapping which **Shard Key ranges (Chunks)** live on which Shards.
3. **Shards:** Each shard is itself a **Replica Set** holding a subset of the data (using **Range-Based** or **Hashed** sharding).

### Tunable Consistency: Write Concern & Read Concern
* **Write Concern (`w`):** Controls durability before acknowledging a write.
  * `w: 1` (fast; only Primary acknowledges) vs. **`w: "majority"`** (safe; waits for a majority of replica set nodes to persist the write).
* **Read Concern:** Controls isolation/freshness (`"local"` for fastest reads vs. `"majority"` to guarantee you never read data that could be rolled back on failover).

---

## 2. Elasticsearch Fundamentals

**Elasticsearch** is a distributed, RESTful **full-text search and analytics engine** built on top of **Apache Lucene**. While MongoDB excels at operational CRUD by ID or indexed fields, Elasticsearch excels at **searching unstructured text, handling typos, ranking relevance, and faceted aggregations** (e.g., *"Show counts by Brand and Price Range"*).

### Relational / MongoDB vs. Elasticsearch Terminology

| SQL | MongoDB | Elasticsearch | E-Commerce Example |
| :--- | :--- | :--- | :--- |
| Table | Collection | **Index** | `products` |
| Row | Document | **Document (JSON)** | `{ "name": "Wireless Headphones", "price": 199 }` |
| Column | Field | **Field** | `name`, `price`, `brand` |
| Schema | Flexible / Validator | **Mapping** | Defines `name` as `text` (analyzed) vs. `sku` as `keyword` (exact) |

### The Secret Weapon: The Inverted Index
A normal database B-Tree maps `Document_ID → Text`, which forces a slow full scan to find a word inside a sentence. Elasticsearch flips this around with an **Inverted Index**—mapping every **Term (Word) $\rightarrow$ List of Document IDs** (plus frequency and position):

```text
Documents:
  Doc 1: "Wireless Noise Cancelling Headphones"
  Doc 2: "Wired Gaming Headphones"

Inverted Index:
  Term           │ Posting List (Doc IDs)
  ───────────────┼───────────────────────
  cancel         │ [Doc 1]
  game           │ [Doc 2]
  headphone      │ [Doc 1, Doc 2]
  nois           │ [Doc 1]
  wire           │ [Doc 2]
  wireless       │ [Doc 1]
```

Searching for `"wireless headphones"` simply intersects `[Doc 1]` $\cap$ `[Doc 1, Doc 2]` = **`[Doc 1]`** in **milliseconds**, even across 100 million products!

### The Text Analysis Pipeline
Before text enters the Inverted Index (and when a user types a search query), it passes through an **Analyzer**:
1. **Character Filters:** Strip HTML tags or normalize characters (`&` $\rightarrow$ `and`).
2. **Tokenizer:** Split text into individual words/tokens (`"Wireless Noise-Cancelling"` $\rightarrow$ `["Wireless", "Noise", "Cancelling"]`).
3. **Token Filters:**
   * **Lowercase:** `"Wireless"` $\rightarrow$ `"wireless"`.
   * **Stop-word removal:** Drop noise words (`"the"`, `"a"`, `"of"`).
   * **Stemming:** Reduce words to their root (`"Cancelling"` $\rightarrow$ `"cancel"`, `"Headphones"` $\rightarrow$ `"headphone"`).
   * **Synonyms:** Map `"earbuds"` $\leftrightarrow$ `"headphones"`.

> [!tip] `text` vs. `keyword` Fields
> * **`text`:** Runs through the Analyzer—use for full-text search (`product_name`, `description`).
> * **`keyword`:** Stored **as-is** without tokenizing—use for exact-match filters, sorting, and aggregations (`sku`, `brand`, `category`).

### Relevance Scoring: BM25
Elasticsearch doesn't just return *matching* products—it ranks the **best** matches first using **BM25 (Best Matching 25)**, which scores each document based on:
* **TF (Term Frequency):** How often the search term appears in the document (with diminishing returns).
* **IDF (Inverse Document Frequency):** Rare terms (like `"anc"` or `"sony"`) carry much more weight than common terms (like `"black"`).
* **Field Length Normalization:** A match in a short `title` scores higher than a match buried in a 1,000-word `description`.
* **Fuzzy Matching:** Uses **Levenshtein Edit Distance** (1–2 character edits) so `"headfones"` still matches `"headphones"`!

### Distributed Architecture & Near-Real-Time (NRT) Search
* **Shards & Replicas:** Every Elasticsearch Index is split into **Primary Shards** (each shard is a complete **Lucene instance**) and **Replica Shards** for read scaling and High Availability.
* **Near-Real-Time (NRT) & Translog:** New documents are written to an in-memory buffer **and** an on-disk **Translog** (Elasticsearch's WAL for crash durability), then made searchable via a lightweight **`refresh`** (default every **1 second**)—meaning a newly added product is searchable within ~1 second, while periodic Lucene **`flush`** commits segments to disk.
* **Not a Primary Source of Truth:** Because Elasticsearch prioritizes search speed and NRT indexing over strict ACID transactions, production architectures keep the **Source of Truth in SQL or MongoDB** and sync changes to Elasticsearch asynchronously (via Change Streams / Kafka / Debezium).

---

## Quick-Reference Cheat Sheet

| Concept | Core Takeaway |
| :--- | :--- |
| **MongoDB WiredTiger** | Default storage engine with **document-level MVCC**, B-Tree indexes, compression, and WAL journaling. |
| **MongoDB Replica Set** | Primary + Secondaries syncing via **Oplog**; Raft-like automatic failover. |
| **MongoDB Sharded Cluster** | **`mongos`** (router) + **Config Servers** (chunk metadata) + **Shards** (Replica Sets). |
| **Inverted Index** | Maps `Term → [Doc IDs]`; powers millisecond full-text search across millions of documents. |
| **Analyzer Pipeline** | Character Filters $\rightarrow$ Tokenizer $\rightarrow$ Token Filters (lowercase, stemming, synonyms). |
| **BM25 & NRT** | Ranks search relevance via TF/IDF/length; new writes become searchable after a ~1s **refresh** (NRT). |

---

**Previous Chapter:** [[01 - NoSQL Foundations & Core Data Models]]
**Next Chapter:** [[03 - Redis Internals & Distributed Architecture]] *(deep dive into Redis's single-threaded event loop, rich data structures, RDB/AOF persistence, replication, and transactions).*

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[02 - Index Data Structures]] — B-Trees/B+ Trees vs. Inverted Indexes
- [[05 - Timestamp Ordering, Optimistic Control & MVCC]] — Document-level MVCC in WiredTiger
- [[03 - Logging & Crash Recovery]] — MongoDB Journal & Elasticsearch Translog as WALs
- [[02 - Database Replication]] — MongoDB Oplog & Replica Set failover
- [[03 - Partitioning & Sharding]] — MongoDB Sharded Cluster architecture
<!-- DBMS-LINKS-END -->
