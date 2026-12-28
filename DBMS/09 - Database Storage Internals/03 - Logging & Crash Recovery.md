# Logging & Crash Recovery

> [!abstract] Chapter Goal
> Understand how a DBMS guarantees **Atomicity** and **Durability** even when dirty pages sit in volatile RAM ([[02 - Buffer Management & Memory Caching]]) and the server suddenly loses power—covering **Write-Ahead Logging (WAL)**, **Undo/Redo Logs**, **Checkpoints**, and the **ARIES Recovery Algorithm**.

> [!info] Running Example (Continued from Chapters 1 & 2)
> ```sql
> UPDATE users SET city = 'Lucknow' WHERE user_id = 101; -- Old value: 'Kanpur'
> ```
> In Chapter 2, `Page 42` was modified in RAM (`is_dirty = TRUE`), but **not** yet flushed to disk. What if the power goes out right after `COMMIT`—or right *before* `COMMIT`?

---

## 1. The Core Problem: STEAL / NO-FORCE

To achieve high performance, modern Buffer Pool Managers use a **STEAL / NO-FORCE** policy:

| Policy       | Meaning                                                                                                      | Recovery Consequence                                                                                                                   |
| :----------- | :----------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------- |
| **STEAL**    | The Buffer Manager **is allowed** to flush an *uncommitted* transaction's dirty page to disk if RAM is full. | If that transaction later aborts or crashes, its changes are already on disk $\implies$ requires **UNDO** (for **Atomicity**).         |
| **NO-FORCE** | On `COMMIT`, the DBMS does **NOT** force all dirty data pages to disk immediately (random I/O is too slow).  | If the server crashes before those pages flush, committed changes are lost from RAM $\implies$ requires **REDO** (for **Durability**). |

> [!tip] Why Sequential Log Writes Beat Random Page Flushes
> Flushing dirty data pages on every `COMMIT` causes slow **random disk I/O** scattered across huge table files. Appending a tiny log record to a **sequential log file** takes a single fast sequential write—and still guarantees 100% Durability!

---

## 2. Write-Ahead Logging (WAL)

**Write-Ahead Logging (WAL)** is the golden rule of database crash recovery: **every modification to a database page must be recorded in the persistent log on disk *before* the modified data page is written to disk.**

### The Two Strict Rules of WAL
1. **Before Flushing a Dirty Page (Undo Rule):** Every log record describing a change to a page must be flushed to stable storage (`fsync`) **before** that dirty data page is allowed to be written to disk.
2. **Before Confirming `COMMIT` (Redo Rule):** All log records for a transaction—including its `<COMMIT>` record—must be flushed to stable storage **before** the DBMS reports `COMMIT` success to the client.

### Log Sequence Number (LSN)
Every log record is assigned a monotonically increasing **LSN** (e.g., byte offset in the log file).
* Every data page header stores a **`pageLSN`**—the LSN of the last log record that modified that page.
* The Buffer Manager refuses to flush a dirty page to disk until `flushedLSN >= pageLSN`.

---

## 3. Undo Logs vs. Redo Logs

A single WAL record for our running `UPDATE` looks like:

$$\langle \text{LSN}=501,\; T_1,\; \text{Page } 42,\; \text{Before-Image}=\text{'Kanpur'},\; \text{After-Image}=\text{'Lucknow'} \rangle$$

Depending on the engine (e.g., PostgreSQL uses unified WAL + MVCC; MySQL InnoDB separates them), logging serves two distinct purposes:

### Undo Logs (Atomicity & Rollback)
* **Stores:** The **Before-Image** (old value: `'Kanpur'`).
* **Purpose:** Reverses changes made by **uncommitted / aborted** transactions (also used by InnoDB to serve older row versions for **MVCC**!).
* **When Used:** During explicit `ROLLBACK`, deadlock aborts, or the **Undo Phase** of crash recovery.

### Redo Logs (Durability & Replay)
* **Stores:** The **After-Image** (new value: `'Lucknow'`) or physical page delta.
* **Purpose:** Replays changes made by **committed** transactions whose dirty pages had not yet been flushed to disk when a crash occurred.
* **When Used:** During the **Redo Phase** of crash recovery.

| Feature                    | Undo Log                                           | Redo Log                                          |
| :------------------------- | :------------------------------------------------- | :------------------------------------------------ |
| **ACID Property Enforced** | **Atomicity** (and MVCC Isolation)                 | **Durability**                                    |
| **Data Stored**            | **Before-Image** (old value)                       | **After-Image** (new value / page delta)          |
| **Triggered By**           | `STEAL` policy / `ROLLBACK`                        | `NO-FORCE` policy / Crash after `COMMIT`          |
| **Recovery Direction**     | Applied **backward** (newest $\rightarrow$ oldest) | Applied **forward** (oldest $\rightarrow$ newest) |

---

## 4. Checkpoints

Without checkpoints, recovering from a crash would require scanning the **entire WAL from day one**, which could take hours!

A **Checkpoint** is a periodic synchronization point that flushes dirty pages to disk and records a `<CHECKPOINT>` entry in the log, guaranteeing that **everything before the checkpoint is safely on disk**.

### Sharp vs. Fuzzy Checkpoints

| Type                                | How It Works                                                                                                                                                                                         | Pros & Cons                                                                           |
| :---------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------ |
| **Sharp (Blocking) Checkpoint**     | Freezes all active transactions, flushes **all** dirty pages to disk, writes `<CHECKPOINT>`, then resumes.                                                                                           | Simple recovery, **terrible in production** (causes noticeable latency freezes!).     |
| **Fuzzy (Non-Blocking) Checkpoint** | Writes `<BEGIN_CHECKPOINT>` and `<END_CHECKPOINT>` (recording active transactions and the Dirty Page Table) **while transactions keep running**; dirty pages flush asynchronously in the background. | **Zero downtime!** Standard in all modern databases (PostgreSQL, InnoDB, SQL Server). |

---

## 5. Crash Recovery

When a database restarts after a sudden power loss or kernel panic, the **Recovery Manager** inspects the WAL starting from the **last Checkpoint** and sorts every transaction into one of two buckets:

1. **Winners (Committed before crash):** Have a `<COMMIT>` record in the log $\implies$ must be **REDONE** (ensure all changes are on disk).
2. **Losers (Active / Uncommitted at crash):** Have `<BEGIN>` but no `<COMMIT>` in the log $\implies$ must be **UNDONE** (erase any `STEAL` changes that leaked to disk).

```text
Time ─────────────────────────────────────────► CRASH!
                 │
   T1: ──[BEGIN]─┼──[UPDATE]──[COMMIT]          (Winner → REDO)
   T2: ────[BEGIN]──[UPDATE]──────────────────X (Loser  → UNDO)
                 │
            [CHECKPOINT]
```

---

## 6. Database Recovery Algorithms (ARIES)

**ARIES** (*Algorithms for Recovery and Isolation Exploiting Semantics*) is the gold-standard crash recovery algorithm used as the blueprint for **PostgreSQL, MySQL InnoDB, SQL Server, and IBM DB2**.

### Core ARIES Principles
1. **Write-Ahead Logging (WAL)** under **STEAL / NO-FORCE**.
2. **Repeating History During Redo:** Replay *everything* (even loser transactions!) to reconstruct the exact state of the database at the moment of the crash before undoing losers.
3. **Logging Changes During Undo:** Write **Compensation Log Records (CLRs)** while undoing losers—so if the database **crashes *again* mid-recovery**, it never repeats already-completed undo work!

### The 3 Phases of ARIES Recovery

#### Phase 1: Analysis *(Forward pass from last Checkpoint)*
* Scans the log forward from the last `<CHECKPOINT>` to the end of the log.
* Reconstructs two in-memory tables:
  1. **Active Transaction Table (ATT):** Identifies all **Loser** transactions (active at crash time).
  2. **Dirty Page Table (DPT):** Identifies which pages might have been dirty at crash time and the earliest **`recLSN`** where Redo must begin.

#### Phase 2: Redo *(Forward pass from smallest `recLSN`)*
* Scans forward from the smallest `recLSN` in the DPT to the end of the log.
* For every update log record affecting page $P$:
  * **Skip** if: (1) $P$ is not in DPT, (2) **`record.LSN < DPT[P].recLSN`** *(checked in memory without even reading page $P$ from disk!)*, or (3) after reading $P$, **`pageLSN >= record.LSN`** (the change is already on disk).
  * Otherwise, **reapply the change** and set `pageLSN = record.LSN`.
* *Result:* The database is now in the **exact state it was in 1 millisecond before the crash** ("Repeating History").

#### Phase 3: Undo *(Backward pass from end of log)*
* Scans **backward** through the log, undoing all operations of every **Loser** transaction in the ATT (following each transaction's `prevLSN` chain).
* For every undone operation, writes a **CLR (Compensation Log Record)** to the WAL so recovery is **idempotent** (safe even if another crash occurs during recovery).
* Once all losers are undone, recovery is complete and normal queries resume!

---

## Quick-Reference Cheat Sheet

| Concept              | Core Takeaway                                                                                                                                                   |
| :------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **STEAL / NO-FORCE** | Allows flushing uncommitted pages (needs **Undo**) and defers flushing committed pages (needs **Redo**).                                                        |
| **WAL Rule**         | Log record **must** hit disk before the dirty data page or `COMMIT` confirmation.                                                                               |
| **Undo Log**         | Stores **Before-Image**; enforces **Atomicity** (applied backward).                                                                                             |
| **Redo Log**         | Stores **After-Image**; enforces **Durability** (applied forward).                                                                                              |
| **Fuzzy Checkpoint** | Bounds recovery scan time without freezing active transactions.                                                                                                 |
| **ARIES 3 Phases**   | **1. Analysis** (find losers & dirty pages) $\rightarrow$ **2. Redo** (repeat history forward) $\rightarrow$ **3. Undo** (roll back losers backward with CLRs). |

---

**Previous Chapter:** [[02 - Buffer Management & Memory Caching]]
**Next Chapter:** [[04 - InnoDB Storage Engine Internals]] *(how MySQL's InnoDB brings Pages, Buffer Pool, Data Dictionary, Redo Logs, and Undo Logs together in production).*

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[01 - Transaction Fundamentals & Schedules]] — Enforcing Atomicity (Undo) and Durability (Redo)
- [[02 - Serializability & Recoverability]] — Strict schedules enabling clean before-image Undo
- [[05 - Timestamp Ordering, Optimistic Control & MVCC]] — Dual role of Undo Logs in MVCC
- [[02 - Database Replication]] — Streaming WAL/Binlog from Primary to Read Replicas
- [[03 - Backups & Point-in-Time Recovery]] — Archiving WAL segments for Point-in-Time Recovery (PITR)
- [[03 - Redis Internals & Distributed Architecture]] — Redis AOF as a WAL equivalent
<!-- DBMS-LINKS-END -->
