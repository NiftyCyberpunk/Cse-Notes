# Distributed Consistency, Transactions & Systems

> [!abstract] Chapter Goal
> Master the fundamental laws and coordination protocols of multi-node databases—understanding the **CAP Theorem**, choosing between **Strong** and **Eventual Consistency**, executing atomic cross-shard writes with **Two-Phase Commit (2PC)**, and surveying real-world **Distributed Database Systems**.

> [!info] E-Commerce Evolution (Stage 4 — Final Stage)
> Our `orders` service is now **replicated** ([[02 - Database Replication]]) and **sharded** across multiple servers ([[03 - Partitioning & Sharding]]).
> **New Bottleneck:** A customer clicks **"Checkout"**, which must atomically deduct stock from the `inventory` shard **AND** insert a new row into the `orders` shard—while the network link between our data centers might drop packets at any second!

---

## 1. CAP Theorem

Formulated by Eric Brewer, the **CAP Theorem** states that any distributed data store can simultaneously guarantee **at most two** of the following three properties:

1. **C — Consistency (Linearizability):** Every read receives the **most recent write** (or an error). All nodes see the exact same data at the exact same time.
2. **A — Availability:** Every request sent to a non-failing node receives a **non-error response**—without guaranteeing it contains the most recent write.
3. **P — Partition Tolerance:** The system continues to operate despite **network partitions** (dropped or delayed messages between nodes).

### The Real-World Reality: It Is Always CP vs. AP!
In real distributed networks, **network partitions (`P`) are unavoidable** (cables get cut, switches fail, GC pauses drop packets). Therefore, you **cannot** sacrifice `P`—when a partition occurs, you must choose between **CP** and **AP**:

| Choice                                      | What Happens During a Network Partition?                                                               | E-Commerce Example                                                                                                            | Real-World Systems                                                                       |
| :------------------------------------------ | :----------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------- |
| **CP (Consistency + Partition Tolerance)**  | Rejects writes/reads on the disconnected side (returns an error) to prevent stale or conflicting data. | **Payment / Inventory Deduction:** Never allow double-selling the last iPhone; better to show "Try again" than corrupt stock. | **PostgreSQL (Sync), CockroachDB, Google Spanner, MongoDB (majority), HBase, Zookeeper** |
| **AP (Availability + Partition Tolerance)** | Both sides stay online and accept reads/writes—even if they temporarily return stale data or diverge.  | **Shopping Cart / Product Reviews:** Let users keep adding items to their cart; merge conflicts later when the network heals. | **Apache Cassandra, Amazon DynamoDB (default), CouchDB**                                 |

> [!tip] Beyond CAP: PACELC Theorem
> CAP only describes behavior *during a partition*. **PACELC** adds what happens during **normal operation (Else)**:
> * **If Partition (P):** Choose **A**vailability or **C**onsistency.
> * **Else (E — Normal Operation):** Choose **L**atency (fast async writes) or **C**onsistency (slower sync replication).

---

## 2. Strong Consistency vs. Eventual Consistency

These two models represent the two ends of the consistency spectrum in distributed databases.

### Strong Consistency
* **Guarantee:** Immediately after a write completes, **every subsequent read from any node** is guaranteed to see that new value (behaves as if there is only a single copy of the data).
* **How It Is Achieved:** Synchronous replication, consensus protocols (**Raft / Paxos**), or **Quorum Reads/Writes** where:
  $$R + W > N$$
  *(where $N$ = total replicas, $W$ = write quorum, $R$ = read quorum—guaranteeing at least one overlapping node holds the latest write; note that $R + W > N$ alone does **not** guarantee strict **Linearizability** under sloppy quorums, clock-skew LWW, or partial failed writes without consensus or synchronous read-repair).*
* **Trade-Off:** Higher write/read latency and lower availability during network partitions.
* **Best For:** Bank ledgers, inventory counts, seat reservations, order payments.

### Eventual Consistency
* **Guarantee:** If no new updates are made to a data item, **all replicas will eventually converge** to the exact same value—but temporary stale reads are allowed in the meantime.
* **How It Is Achieved:** Asynchronous replication, gossip protocols, and conflict resolution (e.g., **Last-Write-Wins (LWW)** or **CRDTs**).
* **Trade-Off:** Ultra-low latency and high availability, but application code must tolerate stale reads and anomalies.
* **Best For:** Social media likes, view counters, product catalogs, user activity feeds.

| Feature                   | Strong Consistency                      | Eventual Consistency                      |
| :------------------------ | :-------------------------------------- | :---------------------------------------- |
| **Stale Reads Possible?** | **No**                                  | **Yes** (temporarily)                     |
| **Latency**               | Higher (waits for network coordination) | **Lowest** (local reads/writes)           |
| **Availability**          | Lower during partitions                 | **Highest**                               |
| **Developer Complexity**  | Low (behaves like a single DB)          | Higher (must handle stale data/conflicts) |

---

## 3. Distributed Transactions

A **Distributed Transaction** is a single logical transaction that reads or modifies data across **two or more independent database nodes (shards)**.

* **E-Commerce Checkout Example:**
  1. **Shard A (`inventory`):** `UPDATE inventory SET stock = stock - 1 WHERE sku = 'PHONE-1';`
  2. **Shard B (`orders`):** `INSERT INTO orders (user_id, sku, amount) VALUES (101, 'PHONE-1', 999);`
* **The Challenge:** Both shards must **commit together** or **abort together** (Distributed Atomicity). If Shard A commits and Shard B crashes, we lost 1 unit of inventory with no order!

---

## 4. Two-Phase Commit (2PC)

**Two-Phase Commit (2PC)** is the classic atomic commitment protocol used to coordinate a distributed transaction across multiple shards (**Participants**) using a central **Coordinator**.

```text
   Coordinator                      Shard A (Inventory)        Shard B (Orders)
        │                                    │                         │
        │─── Phase 1: PREPARE ──────────────►│                         │
        │─── Phase 1: PREPARE ───────────────┼────────────────────────►│
        │◄── VOTE_COMMIT (locks held, WAL) ──│                         │
        │◄── VOTE_COMMIT (locks held, WAL) ──┼─────────────────────────│
        │                                    │                         │
        │  [Coordinator writes COMMIT to WAL]│                         │
        │                                    │                         │
        │─── Phase 2: COMMIT ───────────────►│                         │
        │─── Phase 2: COMMIT ────────────────┼────────────────────────►│
        │◄── ACK ────────────────────────────│                         │
        │◄── ACK ────────────────────────────┼─────────────────────────│
```

### Phase 1: Prepare (Voting Phase)
1. The **Coordinator** sends a `PREPARE` message to all Participants (Shard A and Shard B).
2. Each Participant executes the transaction locally, acquires all locks, writes its **Undo/Redo WAL** to disk, and replies:
   * **`VOTE_COMMIT` (Yes):** *"I promise I can commit this, even if I crash and reboot."*
   * **`VOTE_ABORT` (No):** *"Constraint failed / deadlock / error—I cannot commit."*

### Phase 2: Commit / Abort (Decision Phase)
* **If ALL Participants voted `VOTE_COMMIT`:**
  1. Coordinator writes `<COMMIT>` to its own durable log.
  2. Coordinator sends `COMMIT` to all Participants.
  3. Participants finalize the commit, release locks, and send `ACK`.
* **If ANY Participant voted `VOTE_ABORT` (or timed out):**
  1. Coordinator writes `<ABORT>` to its log and sends `ABORT` to all Participants.
  2. Participants roll back their local changes and release locks.

### Why 2PC Is Often Avoided at Massive Scale
1. **Blocking Protocol (Coordinator Crash):** If the Coordinator crashes *after* Shard A replies `VOTE_COMMIT` but *before* Phase 2 arrives, Shard A is stuck **in-doubt**—it **cannot** commit or abort and must hold its row locks indefinitely until the Coordinator recovers!
2. **High Latency:** Requires **2 full network round-trips** plus multiple synchronous disk `fsync`s.

> [!tip] Modern Microservice Alternative: The Saga Pattern
> Instead of holding distributed locks via 2PC across microservices, modern e-commerce backends often use **Sagas**: a sequence of **local transactions** where each step publishes an event to trigger the next. If a later step fails (e.g., payment declined), the system runs **Compensating Transactions** (e.g., `stock = stock + 1`) to undo earlier steps—trading strict isolation for high availability!

---

## 5. Distributed Database Systems

Modern **Distributed Database Systems** combine **Replication**, **Sharding**, **Consensus**, and **Distributed Transactions** into a single unified platform so developers don't have to build sharding routers by hand.

### Three Major Architectural Categories

| Category                               | Core Design                                                                                                        | Examples                                                                | Best For                                                                   |
| :------------------------------------- | :----------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------- | :------------------------------------------------------------------------- |
| **Distributed SQL (NewSQL)**           | Full relational SQL + ACID + horizontal sharding + **Raft/Paxos** consensus (Strong Consistency / CP).             | **Google Spanner**, **CockroachDB**, **TiDB**, **YugabyteDB**           | Global financial apps, e-commerce checkouts needing SQL + horizontal scale |
| **NoSQL (AP / Eventually Consistent)** | Masterless / Dynamo-style consistent hashing + tunable quorums; sacrifices cross-row ACID for extreme write scale. | **Apache Cassandra**, **Amazon DynamoDB**, **ScyllaDB**                 | IoT telemetry, messaging, massive high-write catalogs                      |
| **Distributed OLAP (Data Warehouses)** | Columnar storage + MPP (Massively Parallel Processing) across hundreds of nodes for analytics.                     | **Snowflake**, **Google BigQuery**, **ClickHouse**, **Amazon Redshift** | BI dashboards, petabyte-scale aggregations                                 |

---

## Master Unit Cheat Sheet (Chapters 1–4)

| Chapter                                 | Core Concepts                                                              | Key Takeaway                                                                                                                                            |
| :-------------------------------------- | :------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Ch. 1: Architecture & Connections**   | Client-Server, Two/Three-Tier, Connection Overhead, Pooling                | Three-Tier + **Connection Pooling** (HikariCP / PgBouncer) prevents `max_connections` crashes.                                                          |
| **Ch. 2: Replication**                  | Primary-Replica, Sync vs. Async, Replication Lag                           | Scales **Reads** & **HA**; async replication is fast but causes **Replication Lag** (stale reads).                                                      |
| **Ch. 3: Partitioning & Sharding**      | Vertical/Horizontal Partitioning, Sharding, Range/Hash, Consistent Hashing | Scales **Writes** & **Storage**; **Consistent Hashing + Vnodes** lets you add shards while moving only $\approx 1/N$ of keys.                           |
| **Ch. 4: Distributed Theory & Systems** | CAP (CP vs. AP), Strong vs. Eventual Consistency, 2PC, NewSQL              | During a partition, pick **CP** or **AP**; **2PC** gives cross-shard atomicity (but blocks on coordinator crash); **NewSQL** automates sharding + ACID. |

---

**Previous Chapter:** [[03 - Partitioning & Sharding]]
**Unit Complete!** Return to [[01 - Database Architecture & Connection Management]] for revision.

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[01 - Transaction Fundamentals & Schedules]] — Single-node ACID vs. distributed transactions
- [[04 - Lock-Based Concurrency Control & Deadlocks]] — How 2PC coordinator crashes leave locks blocked
- [[04 - High Availability, Failover & Disaster Recovery]] — Raft/Paxos consensus & Multi-Region Active-Active DR
- [[01 - NoSQL Foundations & Core Data Models]] — BASE consistency model in AP NoSQL systems
- [[04 - SQL vs. NoSQL & Database Selection]] — Distributed SQL (NewSQL) blurring the SQL/NoSQL line
<!-- DBMS-LINKS-END -->
