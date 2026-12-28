
# Database Replication

> [!abstract] Chapter Goal
> Learn how to scale **read-heavy traffic** and eliminate single points of failure by copying data across multiple servers—covering **Primary-Replica Architecture**, **Synchronous vs. Asynchronous Replication**, and the subtle bugs caused by **Replication Lag**.

> [!info] E-Commerce Evolution (Stage 2)
> Our three-tier `orders` service from [[01 - Database Architecture & Connection Management]] now has Connection Pooling, so it no longer crashes from connection exhaustion.
> **New Bottleneck:** 90% of our traffic is **Reads** (users browsing order history, checking delivery status, running admin reports), which maxes out the CPU of our single database server—and if that server dies, our entire store goes offline!

---

## 1. Database Replication

**Database Replication** is the process of continuously copying data from one database server to one or more other servers so that multiple machines hold an identical (or near-identical) copy of the database.

### Why Replicate?
1. **Read Scalability:** Route `SELECT` queries across multiple replicas while keeping writes on the primary.
2. **High Availability (HA) & Failover:** If the primary server crashes, a replica can be promoted to take over with minimal downtime.
3. **Disaster Recovery & Geo-Locality:** Place replicas in another availability zone or region to survive data-center outages and reduce read latency for distant users.
4. **Isolated Analytics / Backups:** Run heavy BI reports or `pg_dump` backups against a dedicated replica without slowing down live checkouts.

> [!warning] What Replication Does NOT Scale
> Replication **does not scale Writes or Storage size**—every single replica still has to store 100% of the data and replay 100% of the writes! To scale writes and storage, we need **Sharding** ([[03 - Partitioning & Sharding]]).

---

## 2. Primary-Replica Architecture

The most common replication topology in relational databases (PostgreSQL, MySQL) is **Primary-Replica** (also called **Leader-Follower** or *Master-Slave*).

```text
                      ┌──────────────────────┐
                      │   Application Tier   │
                      │   (orders service)   │
                      └─────┬──────────┬─────┘
                            │          │
       Writes (INSERT/      │          │ Reads (SELECT)
       UPDATE/DELETE)       ▼          ▼ (Load Balanced)
                 ┌─────────────┐    ┌─────────────┐   ┌─────────────┐
                 │   PRIMARY   │───►│  REPLICA 1  │   │  REPLICA 2  │
                 │ (Read/Write)│───►│ (Read-Only) │   │ (Read-Only) │
                 └─────────────┘    └─────────────┘   └─────────────┘
                  Streams WAL / Binlog changes
```

### How It Works Under the Hood
1. **Writes go ONLY to the Primary:** When a user places an order (`INSERT INTO orders ...`), the Primary executes it and appends the change to its **WAL** (PostgreSQL) or **Binlog** (MySQL).
2. **Log Shipping / Streaming:** The Primary streams those log records over the network to all Replicas.
3. **Replay on Replicas:** Each Replica applies the exact same log records in order to its own local storage.
4. **Reads go to Replicas:** Our `orders` service routes read-only queries (`GET /orders/history`) to Replica 1 and Replica 2 via a load balancer or proxy (like ProxySQL / Pgpool).

### Failover (When the Primary Dies)
1. **Detection:** Monitoring detects the Primary is unreachable (via missed heartbeats).
2. **Promotion:** The most up-to-date Replica is promoted to become the new Primary.
3. **Reconfiguration:** App servers and remaining Replicas are redirected to the new Primary.
*(Risk: **Split-Brain**—if the old Primary wasn't actually dead, just network-partitioned, two nodes might think they are Primary and accept conflicting writes!)*

---

## 3. Synchronous and Asynchronous Replication

When the Primary commits a new order, **should it wait for the Replicas to confirm they received it before telling the user "Order Placed"?**

### 1. Synchronous Replication
* The Primary **waits** for at least one Replica to write the log to disk and send back an `ACK` **before** returning `COMMIT` success to the client.
* **Pros:** **Zero data loss (RPO = 0)** on Primary crash; Replica is guaranteed to be 100% up-to-date.
* **Cons:**
  * **Higher Write Latency:** Every `COMMIT` pays an extra network round-trip.
  * **Lower Availability:** If the synchronous Replica freezes or disconnects, **all writes on the Primary block**!

### 2. Asynchronous Replication *(Most Common Default)*
* The Primary commits locally and **immediately** returns `OK` to the client, streaming the log to Replicas in the background.
* **Pros:** **Fastest write latency**; Primary keeps accepting writes even if all Replicas go down.
* **Cons:**
  * **Potential Data Loss:** If the Primary explodes before the last 50 ms of logs are streamed, those committed orders are **permanently lost**.
  * **Replication Lag:** Replicas temporarily serve stale data.

### 3. Semi-Synchronous Replication *(The Practical Middle Ground)*
* In **PostgreSQL** (`synchronous_standby_names`), you can make **1 Replica synchronous** while others stay asynchronous (still blocks writes if no sync standby is reachable).
* In **MySQL Semi-Synchronous Replication**, the Primary waits for at least one Replica to **receive and persist the event to its relay log** (not necessarily apply it yet)—and **falls back to Asynchronous** if no ACK arrives within `rpl_semi_sync_master_timeout` so writes stay available *(RPO = 0 only while it has not fallen back to async)*.

| Feature | Synchronous | Asynchronous | Semi-Synchronous |
| :--- | :--- | :--- | :--- |
| **Write Latency** | High (waits for network ACK) | **Lowest** | Moderate |
| **Data Loss on Crash** | **Zero** | Possible (unreplicated tail) | **Zero** (if 1 sync survives) |
| **Stale Reads?** | No (on sync replica) | **Yes** (Replication Lag) | Only on async replicas |
| **Availability** | Drops if replica stalls | **Highest** | High |

---

## 4. Replication Lag

Under **Asynchronous Replication**, there is always a delay—usually a few milliseconds, or **several seconds/minutes** under heavy write bursts—between a write committing on the Primary and appearing on a Replica. This delay is **Replication Lag**.

### The 3 Classic Replication Lag Anomalies (E-Commerce Examples)

1. **Violation of Read-Your-Own-Writes:**
   * A customer clicks **"Place Order"** (writes to Primary) and is immediately redirected to the **"Order Confirmation"** page (reads from Replica 1).
   * Because of 200 ms of replication lag, Replica 1 doesn't have the order yet $\implies$ user sees **"Order Not Found!"**
   * **Fix:** Route a user's reads to the **Primary** for a few seconds after they write (or track the write's LSN and wait until the replica catches up).

2. **Non-Monotonic Reads (Moving Backward in Time):**
   * User refreshes their order status page:
     * Request 1 hits **Replica 1** (up-to-date) $\rightarrow$ sees `"Shipped"`.
     * Request 2 hits **Replica 2** (lagging by 5 seconds) $\rightarrow$ sees `"Processing"`.
   * **Fix:** **Sticky Routing**—always route the same `user_id` to the same Replica.

3. **Inconsistent Prefix Reads (Out-of-Order Causality — Sharded / Multi-Primary Systems):**
   * In a **sharded** or **multi-primary** database (where independent partitions have separate replication streams—unlike a single-primary WAL which replays strictly in order), an admin cancels an order on **Shard A** and posts a refund note on **Shard B**; if Shard B replicates faster than Shard A, an observer sees the refund note before the cancellation appears.

---

## Quick-Reference Cheat Sheet

| Concept | Core Takeaway |
| :--- | :--- |
| **Database Replication** | Copies full data across nodes to scale **Reads** and provide **High Availability** (does *not* scale writes/storage). |
| **Primary-Replica** | All writes $\rightarrow$ Primary; Primary streams WAL/Binlog $\rightarrow$ Read-only Replicas. |
| **Sync vs. Async** | **Sync** = zero data loss, higher latency; **Async** = fast writes, risks data loss & lag. |
| **Replication Lag** | Delay before writes reach replicas; causes stale reads (fix via Read-Your-Own-Writes routing & sticky replicas). |

---

**Previous Chapter:** [[01 - Database Architecture & Connection Management]]
**Next Chapter:** [[03 - Partitioning & Sharding]] *(when a single Primary runs out of write throughput and disk space—Horizontal/Vertical Partitioning, Sharding, Partitioning Strategies, and Consistent Hashing).*

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[03 - Logging & Crash Recovery]] — WAL & Binlog streaming powering replication
- [[03 - Concurrency Problems & Isolation Levels]] — Stale replica reads vs. single-node isolation anomalies
- [[03 - Backups & Point-in-Time Recovery]] — Why Replication is NOT a Backup
- [[04 - High Availability, Failover & Disaster Recovery]] — Automatic failover, quorum & split-brain prevention
- [[02 - Document & Search Engine Internals]] — MongoDB Replica Sets & Oplog replication
- [[03 - Redis Internals & Distributed Architecture]] — Redis async replication & Sentinel failover
<!-- DBMS-LINKS-END -->
