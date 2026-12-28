# Redis Internals & Distributed Architecture

> [!abstract] Chapter Goal
> Go under the hood of **Redis**—the industry-standard **in-memory data structure store**—understanding why its **single-threaded event loop** achieves 100,000+ ops/sec, how to pick the right **Redis Data Structure**, how **RDB & AOF Persistence** survive crashes, and how **Replication** and **Transactions** work.

> [!info] E-Commerce Platform Scenario (Stage 3)
> Our product catalog lives in MongoDB and search is powered by Elasticsearch ([[02 - Document & Search Engine Internals]]).
> **New Bottlenecks:**
> 1. **Shopping Carts & Sessions:** Hitting PostgreSQL on every page load for cart state adds unnecessary latency.
> 2. **API Rate Limiting:** Bots are hammering our login and checkout endpoints during flash sales.
> 3. **Top-Selling Products Leaderboard:** Running `ORDER BY sales_count DESC` on SQL every second is melting the CPU.
> 4. **Flash-Sale Inventory Reservation:** 10,000 users clicking "Buy" for the last 50 sneakers simultaneously.
>
> We introduce **Redis** to handle all four at sub-millisecond speed!

---

## 1. Redis Internals

**Redis** (*Remote Dictionary Server*) is an **in-memory, key-value data structure store** used as a cache, session store, message broker, and real-time analytics engine.

### Why Is Redis So Fast? (100,000+ Ops/Sec on 1 Core!)
1. **Pure In-Memory Execution:** All data lives in **RAM** (nanosecond access vs. millisecond disk I/O).
2. **Single-Threaded Command Execution:**
   * Redis executes all commands sequentially on a **single main thread**.
   * **Why is 1 thread a superpower?** **Zero lock contention** and **zero OS context-switching overhead!** Every single Redis command (like `INCR` or `HSET`) is **inherently atomic**.
   * *(Note: Since Redis 6.0, Redis uses **multi-threaded I/O** for reading/writing network sockets, while command execution itself remains single-threaded!)*
3. **I/O Multiplexing (`epoll` / `kqueue`):** A single event loop monitors tens of thousands of simultaneous client sockets without spawning a thread per connection.
4. **Optimized C Data Structures:** Uses compact, low-level structures (e.g., SDS strings, Skip Lists, Listpacks) to minimize memory fragmentation.

> [!warning] The Golden Rule of Single-Threaded Redis
> **Never run slow $O(N)$ commands in production!** Commands like `KEYS *` (scans millions of keys) or sorting a massive list will **freeze the entire Redis server** for every other user until the command finishes. Always use `SCAN` (incremental cursor) instead of `KEYS *`.

### Memory Management & Eviction Policies
Because RAM is finite, you configure `maxmemory` and an **Eviction Policy** (e.g., `allkeys-lru`, `allkeys-lfu`, `volatile-ttl`, or `noeviction`) so Redis knows what to drop when memory fills up.

---

## 2. Redis Data Structures

Unlike Memcached (which only stores plain strings), Redis is a **data structure server**—meaning you can manipulate complex structures *directly inside Redis* without fetching and re-serializing huge JSON blobs.

| Data Structure | Under-the-Hood Encoding | Key Commands | Time Complexity | E-Commerce Use Case |
| :--- | :--- | :--- | :---: | :--- |
| **String** | SDS (Simple Dynamic String) | `GET`, `SET`, `INCR`, `SETEX` | $O(1)$ | Page caching, **API rate-limit counters**, session tokens |
| **Hash** | Listpack / Hash Table | `HSET`, `HGET`, `HINCRBY`, `HGETALL` | $O(1)$ single field; `HGETALL` is $O(N)$ | **Shopping Cart** (`cart:u_101` $\rightarrow$ `{ "sku_501": 2, "sku_502": 1 }`) |
| **List** | Quicklist (doubly linked list of listpacks) | `LPUSH`, `RPOP`, `LRANGE` | $O(1)$ ends; `LRANGE` is $O(S + N)$ | Background job queues, "Recently Viewed Products" |
| **Set** | Intset / Hash Table | `SADD`, `SISMEMBER`, `SINTER` | $O(1)$ | Unique tags, tracking unique daily visitors, mutual interests |
| **Sorted Set (`ZSET`)** | **Hash Table + Skip List** | `ZADD`, `ZINCRBY`, `ZREVRANGE` | $O(\log N)$ | **Real-Time Top-Selling Products Leaderboard** (ranked by score) |
| **Bitmap / HyperLogLog** | Bit array / Probabilistic registers | `SETBIT`, `PFADD`, `PFCOUNT` | $O(1)$ | Daily active user flags (Bitmap) / Counting 10M unique visitors in **12 KB** (HyperLogLog) |
| **Stream** | Radix Tree + Listpacks | `XADD`, `XREADGROUP` | $O(1)$ | Event log / lightweight Kafka-style order event streaming |

---

## 3. Redis Persistence

Because Redis lives in volatile RAM, a server reboot wipes everything unless **Persistence** is enabled. Redis offers two complementary disk persistence mechanisms:

### 1. RDB (Redis Database Snapshots)
* **How It Works:** Periodically takes a compact, **point-in-time binary snapshot** (`dump.rdb`) of the entire dataset (e.g., *"save every 5 minutes if at least 100 keys changed"*).
* **Zero-Freeze Trick (`fork()` + Copy-on-Write):** The main thread calls OS `fork()` to spawn a child process that writes `dump.rdb` to disk while the parent keeps serving requests!
* **Pros:** Tiny compressed files; **super fast restart/recovery**; ideal for disaster recovery backups.
* **Cons:** **Data loss window!** If Redis crashes between snapshots, you lose the last several minutes of writes.

### 2. AOF (Append-Only File)
* **How It Works:** Appends **every single write command** (`SET`, `HSET`, `INCR`) to a sequential log file (`appendonly.aof`)—just like a database WAL!
* **Fsync Policies (`appendfsync`):**
  * `always`: `fsync` on every write (zero data loss, slowest).
  * **`everysec` (Default):** `fsync` once per second (fast, at most 1 second of data loss).
  * `no`: Let the OS decide (fastest, least durable).
* **AOF Rewrite:** Because the log grows forever, Redis periodically compacts it in the background (e.g., collapsing 1,000 `INCR` commands into a single `SET count 1000`).
* **Pros:** **Much higher durability** (max 1s loss).
* **Cons:** Larger files on disk; **slower restarts** (must replay commands).

### Best Practice: Hybrid Persistence (RDB + AOF)
Modern Redis enables **both**: the AOF file starts with an **RDB binary preamble** (for fast loading) followed by the **AOF tail** (for 1-second durability)!

---

## 4. Redis Replication & High Availability

### Primary-Replica Replication
* **Asynchronous by Default:** All writes go to the **Primary**, which streams write commands to **Replicas** in the background (scales read traffic and provides failover copies).
* **Sync Process:**
  1. **Full Resync:** When a new Replica joins, Primary triggers a background `BGSAVE` (RDB), sends it over the network, and buffers any new writes in a replication backlog.
  2. **Partial Resync (`PSYNC`):** If a Replica briefly disconnects, it sends its last `replication_offset` and only receives the missed tail from the circular replication backlog.

### High Availability & Horizontal Scaling
1. **Redis Sentinel (HA for Single-Primary):** A quorum of Sentinel nodes monitors the Primary, automatically promotes a Replica if the Primary dies, and updates clients.
2. **Redis Cluster (Horizontal Sharding):** Splits the keyspace into **16,384 Hash Slots** (`CRC16(key) % 16384`) distributed across multiple Primary nodes (each with its own Replica)—scaling RAM and write throughput horizontally! *(Use **Hash Tags** like `{user_101}:cart` and `{user_101}:session` to force related keys into the same hash slot for multi-key ops or `MULTI`/`EXEC`.)*

---

## 5. Redis Transactions

Redis supports grouping multiple commands into an atomic batch using **`MULTI`** and **`EXEC`**—but **Redis transactions are very different from SQL ACID transactions!**

```redis
-- Optimistic Locking for Flash-Sale Inventory Check
WATCH stock:sneaker_99
GET stock:sneaker_99          -- Returns "1"

MULTI
  DECR stock:sneaker_99
  HSET cart:u_101 sneaker_99 1
EXEC
```

### How Redis Transactions Work
1. **`MULTI`:** Marks the start of a transaction; subsequent commands are **queued**, not executed yet.
2. **`EXEC`:** Executes **all queued commands sequentially without interruption** (no other client's command can interleave in the middle).
3. **`DISCARD`:** Cancels the transaction and flushes the queue.
4. **`WATCH` (Optimistic Concurrency Control / CAS):** Watches one or more keys before `MULTI`. If *any* other client modifies `stock:sneaker_99` before `EXEC` runs, **`EXEC` aborts and returns `nil`** so our app can retry!

> [!danger] Critical Difference: NO Rollback in Redis!
> If a command inside `MULTI ... EXEC` fails at **queue time** (syntax error / wrong argument count), Redis **discards the entire transaction**. However, if a command fails at **runtime** (e.g., calling `INCR` on a string `"hello"`), **Redis does NOT roll back the previous commands!** It simply returns an error for that one command and continues executing the rest. *(For complex atomic logic with conditionals, production teams use **Lua Scripts** via `EVAL`, which execute atomically on the single thread!)*

---

## Quick-Reference Cheat Sheet

| Concept | Core Takeaway |
| :--- | :--- |
| **Redis Internals** | Pure in-memory + **single-threaded command execution** + I/O multiplexing $\implies$ 100k+ ops/sec with zero lock contention. |
| **Data Structures** | Strings (rate limits), Hashes (carts), Lists (queues), Sets (uniques), **Sorted Sets** (Skip List leaderboards). |
| **RDB vs. AOF** | **RDB** = fast, compact snapshots (risks minutes of loss); **AOF** = append-only command log (max 1s loss). Use **both**! |
| **Replication & Scale** | Async Primary-Replica (`PSYNC`); **Sentinel** for HA failover; **Redis Cluster** (16,384 hash slots) for sharding. |
| **Transactions** | `MULTI`/`EXEC` guarantees atomic batch execution; `WATCH` adds optimistic locking; **no rollback on runtime errors** (use Lua scripts for complex atomicity). |

---

**Previous Chapter:** [[02 - Document & Search Engine Internals]]
**Next Chapter:** [[04 - SQL vs. NoSQL & Database Selection]] *(the complete SQL vs. NoSQL comparison, decision framework, and finalizing our Polyglot Persistence e-commerce architecture).*

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[02 - Buffer Management & Memory Caching]] — In-memory caching & eviction policies (LRU/LFU)
- [[03 - Logging & Crash Recovery]] — Redis AOF vs. relational WAL
- [[05 - Timestamp Ordering, Optimistic Control & MVCC]] — Optimistic locking with WATCH / MULTI / EXEC
- [[02 - Database Replication]] — Async Primary-Replica & partial resync
- [[03 - Partitioning & Sharding]] — Redis Cluster hash slots vs. consistent hashing
- [[04 - High Availability, Failover & Disaster Recovery]] — Redis Sentinel automated failover
<!-- DBMS-LINKS-END -->
