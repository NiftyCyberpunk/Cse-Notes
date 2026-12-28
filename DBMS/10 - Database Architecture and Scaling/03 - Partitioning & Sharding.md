# Partitioning & Sharding

> [!abstract] Chapter Goal
> Learn how to scale **write throughput** and **massive datasets** beyond the limits of a single machine by splitting data across tables and servers—covering **Horizontal vs. Vertical Partitioning**, **Database Sharding**, **Partitioning Strategies**, and **Consistent Hashing**.

> [!info] E-Commerce Evolution (Stage 3)
> Thanks to Read Replicas from [[02 - Database Replication]], our `orders` service handles millions of read queries effortlessly.
> **New Bottleneck:** Our store has grown to **500 million orders (4 TB)** and **20,000 checkouts/second**. Our single Primary database is running out of disk space, B+ Tree indexes no longer fit in RAM, and a single Primary CPU cannot keep up with the write load!

---

## 1. Horizontal and Vertical Partitioning

**Partitioning** is the general technique of splitting a large database table into smaller, more manageable pieces (partitions) to improve query performance, index efficiency, and maintenance—often still within a **single database server**.

### 1. Vertical Partitioning (Splitting by Columns)
Splits a wide table into multiple narrower tables by **columns**, keeping the same Primary Key in each.
* **E-Commerce Example:** Split `users(user_id, email, password_hash, bio, avatar_blob, preferences_json)` into:
  * `users_core(user_id, email, password_hash)` *(hot, narrow, accessed on every login)*
  * `users_profile(user_id, bio, avatar_blob, preferences_json)` *(cold, wide, rarely queried)*
* **Pros:** Keeps frequently accessed rows narrow so more rows fit per $8\text{ KB}/16\text{ KB}$ page and inside the Buffer Pool.
* **Cons:** Requires `JOIN`s if you need columns from both tables; doesn't help when **row count** grows into the billions.

### 2. Horizontal Partitioning (Splitting by Rows)
Splits a tall table into multiple smaller tables by **rows**—every partition has the **exact same schema (columns)**, but holds a disjoint subset of rows.
* **E-Commerce Example:** Split `orders` by year: `orders_2024`, `orders_2025`, `orders_2026`.
* **Pros:**
  * **Partition Pruning:** A query with `WHERE order_date >= '2026-01-01'` scans *only* `orders_2026`, completely ignoring older partitions.
  * **Smaller B+ Trees:** Each partition's index stays small and fits in RAM.
  * **Instant Archiving:** Dropping old data is a fast `DROP TABLE orders_2020` instead of a slow `DELETE` that fragments pages.

---

## 2. Database Sharding

**Database Sharding** is **Horizontal Partitioning across multiple independent database servers (nodes)**. Each server—called a **Shard**—is a completely separate database instance (often with its own Primary + Read Replicas!) holding only a fraction of the total rows.

```text
                      ┌──────────────────────────┐
                      │     Application Tier     │
                      │   (or Sharding Router)   │
                      └────┬───────┬────────┬────┘
                           │       │        │
            shard(user_id) │       │        │
                           ▼       ▼        ▼
          ┌────────────┐ ┌────────────┐ ┌────────────┐
          │  SHARD 1   │ │  SHARD 2   │ │  SHARD 3   │
          │ (Users A–H)│ │ (Users I–P)│ │ (Users Q–Z)│
          │  + Replica │ │  + Replica │ │  + Replica │
          └────────────┘ └────────────┘ └────────────┘
```

### Partitioning vs. Sharding

| Feature                      | Horizontal Partitioning                    | Database Sharding                                              |
| :--------------------------- | :----------------------------------------- | :------------------------------------------------------------- |
| **Where Data Lives**         | Multiple sub-tables on the **same server** | Multiple tables across **different servers**                   |
| **Scales Storage & Writes?** | No (still bound by 1 server's CPU/Disk)    | **Yes** (linearly scales writes, RAM, and disk!)               |
| **Cross-Partition Joins**    | Supported natively by the single DB        | **Very expensive / avoided** (requires network scatter-gather) |

### The Hard Trade-Offs of Sharding
1. **Cross-Shard Joins:** Joining `orders` (sharded by `user_id`) with `products` (sharded by `product_id`) requires fetching data over the network from multiple shards and joining in application memory.
2. **Distributed Transactions:** Updating two rows on different shards atomically requires heavy protocols like **2PC** (covered in [[04 - Distributed Consistency, Transactions & Systems]]).
3. **Hotspots (Celebrity Problem):** If one shard holds a massive merchant or viral user, that single shard gets overwhelmed while other shards sit idle.
4. **Rebalancing:** Adding a new shard means migrating terabytes of data without downtime.

---

## 3. Partitioning Strategies (Choosing a Shard Key)

Every sharded table needs a **Shard Key** (Partition Key)—the column used to decide *which shard* owns a given row. For our `orders` table, `user_id` is a natural shard key because a user's order history all lives on one shard.

### 1. Range-Based Partitioning
Assigns contiguous ranges of the shard key to each shard (e.g., `user_id` `1–1M` $\rightarrow$ Shard 1, `1M–2M` $\rightarrow$ Shard 2; or `order_date` by month).
* **Pros:** Super fast **range queries** (`WHERE order_date BETWEEN ...`) hit only 1 or 2 shards.
* **Cons:** **Severe Write Hotspots!** If sharded by `order_date` or auto-increment `order_id`, **100% of new checkouts hit the newest shard**, leaving older shards completely idle.

### 2. Hash-Based Partitioning
Applies a hash function to the shard key and maps it to a shard using modulo:

$$\text{Shard\_ID} = \text{hash}(\text{user\_id}) \bmod N$$

* **Pros:** **Uniform data distribution**—eliminates write hotspots by spreading new users evenly across all $N$ shards.
* **Cons:**
  * Destroys range queries (must **scatter-gather** across all $N$ shards).
  * **Catastrophic Resharding Problem:** If you scale from $N = 3$ to $N = 4$ shards, $\text{hash}(k) \bmod 4$ changes the destination of **75% of all existing keys** ($\frac{9}{12}$ per $\text{lcm}(3,4)$ cycle; in general $\approx \frac{N}{N+1}$ when growing from $N$ to $N+1$), triggering a massive data migration storm!

### 3. List / Directory-Based Partitioning
Maintains an explicit **lookup table (Directory Service)** mapping specific key values or regions to shards (e.g., `IN` $\rightarrow$ Mumbai Shard, `EU` $\rightarrow$ Frankfurt Shard for GDPR compliance).
* **Pros:** Maximum flexibility; easy to isolate VIP tenants or enforce data-residency laws.
* **Cons:** The lookup table itself becomes a **single point of failure / extra network hop** unless heavily cached.

---

## 4. Consistent Hashing

**Consistent Hashing** solves the **catastrophic resharding problem** of naive $\text{hash}(k) \bmod N$, allowing you to add or remove shards while moving only a **tiny fraction ($\approx 1/N$)** of your data.

### How the Hash Ring Works
1. Imagine the output space of a hash function (e.g., $0$ to $2^{32} - 1$) wrapped into a **circle (Hash Ring)**.
2. **Place Shards on the Ring:** Hash each shard's ID/IP (`hash("Shard 1")`, `hash("Shard 2")`, `hash("Shard 3")`) to place them at positions around the ring.
3. **Place Keys on the Ring:** Hash each row's shard key (`hash(user_id)`) onto the same ring.
4. **Routing Rule:** Walk **clockwise** from the key's position on the ring—the **first shard you encounter** owns that key!

```text
                    0 / 2^32
                   ┌───●───┐
          key_A ──►│       │◄── Shard 1
                  /         \
         Shard 3 │           │
                  \         /◄── key_B (walks clockwise → Shard 2)
                   └───●───┘
                    Shard 2
```

### Why Adding a Shard Is Almost Painless
* Suppose we add **Shard 4** between Shard 1 and Shard 2 on the ring.
* **Only the keys between Shard 1 and Shard 4** (which previously walked clockwise to Shard 2) need to move from Shard 2 $\rightarrow$ Shard 4!
* **All other keys on Shard 1 and Shard 3 don't move at all!**
* On average, adding a shard to an $N$-shard cluster moves only **$\frac{1}{N+1}$** of the keys (instead of nearly 100% with $\bmod N$).

### Virtual Nodes (Vnodes)
With only 3 physical shards on a ring, random hashing might place them unevenly (e.g., Shard 1 gets 60% of the ring, Shard 2 gets 10%).
* **Solution:** Map each physical shard to **100–200 Virtual Nodes** (`"Shard1#1"`, `"Shard1#2"`, ...) scattered all around the ring.
* **Benefits:**
  1. **Near-perfect load balance** across all physical shards.
  2. **Heterogeneous hardware:** Give a beefier server 2x as many Vnodes so it handles 2x the traffic.
  3. **Faster recovery:** If a shard dies, its load is evenly absorbed by *all* remaining shards rather than overwhelming just one neighbor.

---

## Quick-Reference Cheat Sheet

| Concept                     | Core Takeaway                                                                                                  |
| :-------------------------- | :------------------------------------------------------------------------------------------------------------- |
| **Vertical Partitioning**   | Split table by **columns** (separate hot narrow cols from cold wide blobs).                                    |
| **Horizontal Partitioning** | Split table by **rows** on the **same server** (enables partition pruning & smaller indexes).                  |
| **Database Sharding**       | Horizontal partitioning across **multiple servers**—scales **writes** and **storage**.                         |
| **Range vs. Hash Sharding** | **Range** = great range queries, risks write hotspots; **Hash** = even distribution, no range queries.         |
| **Consistent Hashing**      | Places shards & keys on a **Hash Ring** (walk clockwise); adding a shard moves only **$\approx 1/N$** of keys. |
| **Virtual Nodes (Vnodes)**  | Multiple ring positions per physical shard to guarantee even load distribution.                                |

---

**Previous Chapter:** [[02 - Database Replication]]
**Next Chapter:** [[04 - Distributed Consistency, Transactions & Systems]] *(CAP Theorem, Strong vs. Eventual Consistency, Distributed Transactions, Two-Phase Commit (2PC), and real-world Distributed Database Systems).*

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[01 - On-Disk Storage & Page Layout]] — Page density benefits of vertical partitioning
- [[01 - NoSQL Foundations & Core Data Models]] — Horizontal sharding by design in NoSQL engines
- [[02 - Document & Search Engine Internals]] — MongoDB Sharded Clusters (mongos, Config Servers, Shards)
- [[03 - Redis Internals & Distributed Architecture]] — Redis Cluster 16,384 hash slots
<!-- DBMS-LINKS-END -->
