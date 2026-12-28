# InnoDB Storage Engine Internals

> [!abstract] Chapter Goal
> See how every theoretical concept from Chapters 1–3—**Pages**, **Buffer Pools**, **WAL**, **Redo/Undo Logs**, and **MVCC**—comes together in a real-world, production-grade relational engine: **MySQL's InnoDB**.

> [!info] Running Example (Final Stage)
> ```sql
> UPDATE users SET city = 'Lucknow' WHERE user_id = 101;
> ```
> Let's map every step of this `UPDATE` onto InnoDB's actual memory and disk structures.

---

## 1. InnoDB Storage Engine

**InnoDB** is the default, general-purpose **ACID-compliant** storage engine for MySQL (since MySQL 5.5). Unlike MySQL's older `MyISAM` engine (which lacked transactions and used table-level locking), InnoDB is built for high-concurrency OLTP workloads.

### Defining Characteristics of InnoDB
* **Clustered Primary Key Storage:** Every InnoDB table is physically stored as a **B+ Tree clustered index** ordered by its `PRIMARY KEY` (16 KB pages). If you don't define a PK, InnoDB picks the first `UNIQUE NOT NULL` index—or silently creates a hidden 6-byte `DB_ROW_ID`!
* **Row-Level Locking + MVCC:** Uses **Next-Key Locks** for writes and **Undo-Log MVCC** so readers never block writers.
* **Full ACID & Crash Recovery:** Combines **Redo Logs**, **Undo Logs**, and a **Doublewrite Buffer** to survive power loss without data corruption.
* **Foreign Key Enforcement:** Supports `ON DELETE CASCADE` / `RESTRICT` at the engine level.

---

## 2. InnoDB Architecture

InnoDB's architecture is cleanly divided into **In-Memory Structures** (fast RAM) and **On-Disk Structures** (persistent storage).

```text
┌──────────────────────────────────────────────────────────────┐
│                  IN-MEMORY STRUCTURES (RAM)                  │
│  ┌────────────────────────────────────┐  ┌────────────────┐  │
│  │            Buffer Pool             │  │   Log Buffer   │  │
│  │  • Data Pages & Index Pages (16KB) │  │ (Redo entries) │  │
│  │  • Change Buffer (Secondary Idx)   │  └───────┬────────┘  │
│  │  • Adaptive Hash Index (AHI)       │          │           │
│  └─────────────────┬──────────────────┘          │           │
└────────────────────┼─────────────────────────────┼───────────┘
                     │ (Background Flush)          │ (fsync on COMMIT)
                     ▼                             ▼
┌──────────────────────────────────────────────────────────────┐
│                 ON-DISK STRUCTURES (SSD/HDD)                 │
│  • Tablespaces (.ibd files — 16KB Data & Index Pages)        │
│  • Redo Log Files (#ib_redo* — Circular WAL)                 │
│  • Undo Tablespaces (undo_001, undo_002 — Before-Images)     │
│  • Doublewrite Buffer (Prevents torn 16KB page writes)       │
│  • System & Dictionary Tablespaces (ibdata1 & mysql.ibd)     │
└──────────────────────────────────────────────────────────────┘
```

### Key Supporting Subsystems
* **Change Buffer:** When a secondary (non-unique) index page is *not* in RAM during an `INSERT`/`UPDATE`/`DELETE`, InnoDB buffers the change in RAM instead of doing a random disk read, and merges it later when that page is loaded.
* **Adaptive Hash Index (AHI):** Automatically builds an in-memory hash index on top of frequently accessed B+ Tree pages for $O(1)$ lookups.
* **Doublewrite Buffer:** Because an OS/SSD writes in $4\text{ KB}$ chunks while an InnoDB page is $16\text{ KB}$, a crash mid-flush could leave a **torn (half-written) page**. InnoDB writes dirty pages sequentially to the Doublewrite Buffer (dedicated `#ib_16384_*.dblwr` files in MySQL 8.0.20+) *before* writing them to their `.ibd` files, so torn pages can always be repaired cleanly.

---

## 3. InnoDB Buffer Pool

The **InnoDB Buffer Pool** is the heart of MySQL performance—typically allocated **60%–80% of total server RAM** on dedicated database machines.

### How InnoDB Solves Sequential Flooding: Midpoint Insertion LRU
Instead of a naive LRU list ([[02 - Buffer Management & Memory Caching]]), InnoDB splits its LRU list into two sublists:

```text
MRU (Head)                                                LRU (Tail)
┌─────────────────────────────────┬────────────────────────────────┐
│       NEW Sublist (~63%)        │       OLD Sublist (~37%)       │
│         (Hot Pages)             │         (Cold Pages)           │
└─────────────────────────────────┴────────────────────────────────┘
                                  ▲
                           Midpoint Insertion
                     (All newly read pages enter here!)
```

1. **New Page Load:** Every page read from disk enters at the **Midpoint** (the head of the **Old** sublist), *not* at the MRU head.
2. **Promotion to New:** A page only moves to the **New (Hot)** sublist if it is accessed again *after* `innodb_old_blocks_time` (default $1000\text{ ms}$).
3. **Result:** A massive `Seq Scan` (e.g., `mysqldump` or an analytics query) cycles through the **Old** sublist and gets evicted quickly—**never touching the hot index pages** sitting safely in the **New** sublist!

### Three Internal Lists Managed by the Buffer Pool
* **Free List:** Empty frames ready to hold pages.
* **LRU List:** Active clean + dirty pages ordered for eviction.
* **Flush List:** Dirty pages ordered by the **oldest modification LSN** so background threads can flush them and advance checkpoints smoothly.

---

## 4. Data Dictionary

The **Data Dictionary** is InnoDB's internal **System Catalog** storing metadata about every table, column, data type, index, foreign key, and tablespace.

* **Modern MySQL (8.0+):** Replaced the old fragile `.frm` text files with a **unified, transactional Data Dictionary** stored directly inside InnoDB tables (`mysql.ibd`).
* **Why It Matters:**
  * **Atomic DDL:** Operations like `ALTER TABLE`, `CREATE TABLE`, and `DROP TABLE` are now **crash-safe and atomic**—if the server crashes mid-`ALTER`, the metadata never gets out of sync with the actual `.ibd` files!
  * **In-Memory Dictionary Cache:** Active table definitions are cached in RAM so the SQL parser, validator, and optimizer don't have to read metadata from disk on every query.

---

## 5. Redo Log and Undo Log Internals

InnoDB physically separates **Redo Logs** and **Undo Logs**, and each plays a very specific role in our running `UPDATE users SET city = 'Lucknow' WHERE user_id = 101;`.

### Redo Log Internals (Durability)
* **Physical-Logical (Physiological) Logging:** Records exact byte changes inside a specific `Page_ID` (e.g., *"Page 42, offset 8120: change `'Kanpur'` to `'Lucknow'`"*).
* **Circular Buffer on Disk:** Fixed-size files (`#ib_redo*`) written sequentially in a ring. When the write pointer catches up to the checkpoint pointer, InnoDB aggressively flushes dirty pages from the Buffer Pool to free up Redo Log space.
* **Log Buffer $\rightarrow$ Disk (`innodb_flush_log_at_trx_commit`):**
  * **`1` (Default — Full ACID):** Flushes and `fsync`s the Log Buffer to disk on **every `COMMIT`**. Zero data loss.
  * **`2`:** Writes to OS cache on `COMMIT`, `fsync`s once per second (faster, risks 1s of data loss on OS crash).
  * **`0`:** Writes and `fsync`s once per second (fastest, risks 1s of data loss on MySQL crash).

### Undo Log Internals (Atomicity + MVCC)
* **Logical Logging:** Stored inside dedicated **Undo Tablespaces** (`undo_001`, `undo_002`). Records the **logical inverse** of every write (e.g., for an `INSERT`, record a `DELETE`; for our `UPDATE`, store the old value `'Kanpur'`).
* **Hidden Columns on Every Row:** Every InnoDB row carries two hidden fields in its tuple header:
  * `DB_TRX_ID`: ID of the last transaction that modified this row.
  * `DB_ROLL_PTR`: Pointer to the **Undo Log record** containing the previous version of this row.
* **Dual Purpose:**
  1. **Rollback:** If the transaction aborts, InnoDB follows `DB_ROLL_PTR` to restore `'Kanpur'`.
  2. **MVCC Read Views:** If another transaction started *before* our `UPDATE`, it follows the `DB_ROLL_PTR` chain into the Undo Log to read `'Kanpur'` without ever blocking!
* **Purge Thread:** Background thread that deletes old Undo Log records once no active MVCC snapshot needs them anymore.

> [!example] End-to-End Trace of Our Running `UPDATE` in InnoDB
> 1. **Load Page:** Fetch `Page 42` from `users.ibd` into the **Buffer Pool** (Midpoint LRU).
> 2. **Write Undo Log:** Record old value (`'Kanpur'`) in the **Undo Tablespace** and link `DB_ROLL_PTR`.
> 3. **Modify RAM Page:** Update `city = 'Lucknow'` in `Page 42` in the Buffer Pool, mark it **dirty**, and add it to the **Flush List**.
> 4. **Write Redo Log (Internal 2PC with Binlog):** Append the page delta to the **Log Buffer** marked `PREPARE`, write the logical event to MySQL's **Binary Log (`binlog`)**, then mark the Redo entry `COMMIT` so replication and PITR stay crash-consistent.
> 5. **Commit (`fsync`):** Flush the **Redo Log** to disk (`#ib_redo*`) and return `OK` to the client! *(Note: `Page 42` is still dirty in RAM and will be flushed asynchronously later via the Doublewrite Buffer.)*

---

## Master Unit Cheat Sheet (Chapters 1–4)

| Chapter | Core Concepts | Key Takeaway |
| :--- | :--- | :--- |
| **Ch. 1: On-Disk Layout** | Pages ($8\text{–}16\text{ KB}$), Heap Files, Slotted Pages, Tuple Layout | Slotted pages keep external `RID`s (`Page_ID, Slot#`) valid even when variable-length rows shift during compaction. |
| **Ch. 2: Buffer Pool** | Frames, Page Table, Pin Count, Dirty Flag, LRU / CLOCK / Midpoint | Pinning blocks eviction; `CLOCK` and `Midpoint LRU` prevent sequential flooding from wiping hot index pages. |
| **Ch. 3: Logging & Recovery** | STEAL/NO-FORCE, WAL, Undo/Redo, Fuzzy Checkpoints, ARIES | WAL flushes logs before data pages; ARIES recovers via **Analysis $\rightarrow$ Redo (repeat history) $\rightarrow$ Undo (with CLRs)**. |
| **Ch. 4: InnoDB Internals** | Clustered B+ Tree, Midpoint Buffer Pool, Doublewrite, Redo/Undo | InnoDB combines 16 KB clustered pages, Midpoint LRU, circular Redo Logs, and Undo-Log MVCC for full ACID at scale. |

---

**Previous Chapter:** [[03 - Logging & Crash Recovery]]
**Unit Complete!** Return to [[01 - On-Disk Storage & Page Layout]] for revision.

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[01 - Index Fundamentals & Classification]] — Clustered primary index vs. secondary index PK lookup
- [[04 - Lock-Based Concurrency Control & Deadlocks]] — InnoDB Next-Key locking for phantom prevention
- [[05 - Timestamp Ordering, Optimistic Control & MVCC]] — Undo-Log MVCC chains vs. PostgreSQL heap tuples
- [[01 - Query Processing Architecture & Query Plans]] — Role of the Data Dictionary (System Catalog)
- [[03 - Backups & Point-in-Time Recovery]] — Why MySQL PITR uses Binlogs alongside InnoDB physical backups
<!-- DBMS-LINKS-END -->
