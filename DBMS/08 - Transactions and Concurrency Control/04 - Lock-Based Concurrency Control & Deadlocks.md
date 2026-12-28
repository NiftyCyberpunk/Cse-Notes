# Lock-Based Concurrency Control & Deadlocks

> [!abstract] Chapter Goal
> Understand how **Pessimistic Concurrency Control** uses locks to enforce serializability and prevent the anomalies from [[03 - Concurrency Problems & Isolation Levels]]—from basic **S/X Locks** and **Strict 2PL**, to **Gap/Next-Key Locks** for phantom prevention, and **Deadlock Detection & Prevention**.

---

## 1. Pessimistic Concurrency Control

**Pessimistic Concurrency Control** assumes that **conflicts between concurrent transactions are likely**. Therefore, before reading or modifying a data item, a transaction proactively **locks** it to block other transactions from interfering.

* **Core Mantra:** *"Block first, execute safely."*
* **Best For:** High-contention workloads (e.g., inventory counters, bank accounts) where aborting and retrying transactions would be too expensive.
* **Mechanism:** Implemented primarily via **Lock-Based Concurrency Control**.

---

## 2. Lock-Based Concurrency Control & S/X Locks

A **Lock Manager** maintains an in-memory **Lock Table** tracking which transaction holds a lock on which data item (row, page, or table). Transactions request locks before accessing data and wait if an incompatible lock is already held.

### Shared ($S$) and Exclusive ($X$) Locks
1. **Shared Lock ($S$-lock / Read Lock):**
   * Requested before a `READ` operation: $S_i(A)$.
   * Multiple transactions can hold an $S$-lock on $A$ **simultaneously** (readers don't block readers).
2. **Exclusive Lock ($X$-lock / Write Lock):**
   * Requested before a `WRITE` (`UPDATE`, `DELETE`, `INSERT`) operation: $X_i(A)$.
   * Only **one** transaction can hold an $X$-lock on $A$ at a time—blocks all other $S$ and $X$ lock requests.

### Lock Compatibility Matrix

| Requested $\backslash$ Currently Held | **None** | **Shared ($S$)** | **Exclusive ($X$)** |
| :--- | :---: | :---: | :---: |
| **Shared ($S$)** | Granted | **Granted** | Wait |
| **Exclusive ($X$)** | Granted | Wait | Wait |

> [!note] Lock Conversions
> * **Upgrade:** Converting an $S$-lock to an $X$-lock (only allowed if no other transaction holds an $S$-lock on that item).
> * **Downgrade:** Converting an $X$-lock to an $S$-lock.

> [!info] Multiple Granularity & Intention Locks (`IS`, `IX`)
> To lock an entire table (e.g., `ALTER TABLE`) without scanning millions of row locks, databases like InnoDB use **Intention Locks** at the table level:
> * **`IS` (Intention Shared):** Transaction intends to acquire row-level $S$-locks inside the table.
> * **`IX` (Intention Exclusive):** Transaction intends to acquire row-level $X$-locks inside the table.
> Intention locks never conflict with each other (`IS`/`IX` allow concurrent row locks on different rows), but immediately block incompatible table-level $S$/$X$ locks.

---

## 3. Two-Phase Locking (2PL)

Simply acquiring and releasing locks around individual reads and writes is **not enough** to guarantee serializability. **Two-Phase Locking (2PL)** enforces a strict discipline on *when* locks can be acquired and released.

### The Two Phases
Every transaction's execution is divided into two strict phases:
1. **Growing Phase:** The transaction may **acquire** locks (and upgrade $S \rightarrow X$), but **cannot release** any lock.
2. **Shrinking Phase:** The transaction may **release** locks (and downgrade $X \rightarrow S$), but **cannot acquire** any new lock.

```text
Locks Held
    ▲          Lock Point
    │             ▲
    │            / \
    │  Growing  /   \  Shrinking
    │  Phase   /     \ Phase
    │ (Acquire/       \ (Release
    │  Only) /         \ Only)
    └───────/───────────\────────► Time
```

* **Lock Point:** The exact moment a transaction acquires its final lock. The equivalent serial order of a 2PL schedule is determined by the order of transactions' **Lock Points**.
* **Guarantee:** Basic 2PL **guarantees Conflict Serializability**.
* **Two Major Flaws of Basic 2PL:**
  1. **Cascading Rollbacks:** If $T_1$ releases its $X$-lock on $A$ during its shrinking phase (before committing), $T_2$ can read $A$; if $T_1$ then aborts, $T_2$ must also abort!
  2. **Deadlocks:** Two transactions can wait on each other's locks forever.

---

## 4. Strict 2PL (and Rigorous 2PL)

To eliminate cascading rollbacks, real-world databases use **Strict 2PL** (or **Rigorous 2PL**).

### Strict 2PL
* Follows 2PL, **PLUS** holds **all Exclusive ($X$) locks until the transaction commits or aborts**.
* **Guarantees:** **Conflict Serializability** + **Strict Schedules** (no dirty reads, no cascading rollbacks).

### Rigorous 2PL
* Even stricter: holds **both Shared ($S$) and Exclusive ($X$) locks until commit or abort**.
* In Rigorous 2PL, the shrinking phase happens instantaneously at `COMMIT`/`ABORT`, and transactions serialize in their exact **commit order**.

| Protocol | Conflict Serializable? | Cascadeless / Strict? | Deadlock-Free? |
| :--- | :---: | :---: | :---: |
| **Basic 2PL** | **Yes** | No | No |
| **Strict 2PL** | **Yes** | **Yes** | No |
| **Rigorous 2PL** | **Yes** | **Yes** | No |

---

## 5. Solving Phantoms: Predicate, Gap & Next-Key Locks

Row-level 2PL locks **existing rows**, so it prevents Dirty Reads and Non-Repeatable Reads—but it **cannot lock a row that doesn't exist yet**, allowing **Phantom Reads** on range queries like:
```sql
SELECT * FROM accounts WHERE balance > 1000 FOR UPDATE;
```

### 1. Predicate Locks
* **Concept:** Instead of locking specific rows, lock the **logical `WHERE` condition (predicate)** itself (e.g., lock the rule `balance > 1000`). Any concurrent `INSERT` or `UPDATE` satisfying `balance > 1000` is blocked.
* **Reality:** Checking arbitrary predicates on every insert is **too slow** to implement directly as blocking locks. *(PostgreSQL uses lightweight, non-blocking **SIREAD predicate locks** inside Serializable Snapshot Isolation to detect conflicts.)*

### 2. Gap Locks
* **Concept:** Used on **B+ Tree indexes**. Instead of locking a row, a **Gap Lock** locks the **empty interval (gap) between two index keys** (or before the first key / after the last key).
* **Effect:** Blocks any other transaction from **inserting** a new row into that gap, preventing phantoms!

### 3. Next-Key Locks *(MySQL InnoDB Default)*
* **Formula:**
  $$\text{Next-Key Lock} = \text{Record Lock (on an index key)} + \text{Gap Lock (on the gap immediately before it)}$$
* **Example:** If an index on `balance` has keys `500, 1000, 2000`, InnoDB's Next-Key Locks cover half-open intervals:
  $$(-\infty, 500],\; (500, 1000],\; (1000, 2000],\; (2000, +\infty)$$
* Locking `WHERE balance > 1000` places Next-Key Locks on `(1000, 2000]` and `(2000, +\infty)`, completely blocking any concurrent `INSERT` of `balance = 1500` or `balance = 5000`!

---

## 6. Deadlocks

A **Deadlock** occurs when two or more transactions are **permanently blocked**, each holding a lock that the other needs to proceed.

> [!example] Classic Deadlock
> | Time | $T_1$ | $T_2$ |
> | :---: | :--- | :--- |
> | 1 | $X_1(A)$ *(Granted)* | |
> | 2 | | $X_2(B)$ *(Granted)* |
> | 3 | $X_1(B)$ *(Waits for $T_2$)* | |
> | 4 | | $X_2(A)$ *(Waits for $T_1$ $\rightarrow$ **DEADLOCK!**)* |

---

## 7. Deadlock Detection and Prevention

Databases handle deadlocks using one of two philosophies: **let them happen and break them (Detection)**, or **never allow a cycle to form (Prevention)**.

### Approach A: Deadlock Detection *(Most Common in Modern RDBMS)*
1. **Wait-For Graph (WFG):**
   * Nodes = active transactions.
   * Directed edge $T_i \rightarrow T_j$ means "$T_i$ is waiting for a lock held by $T_j$."
   * The DBMS periodically checks the WFG for **cycles** ($T_1 \rightarrow T_2 \rightarrow T_1$).
   * **Cycle found** $\implies$ **Deadlock!**
2. **Recovery (Victim Selection):**
   * The DBMS picks one transaction in the cycle as the **victim**, **aborts (rolls back)** it to release its locks, and restarts it.
   * *Victim criteria:* Choose the transaction that has done the **least work**, holds the **fewest locks**, or is the **youngest** (to avoid starvation).
3. **Lock Timeouts (Simpler Alternative):**
   * If a transaction waits longer than a threshold (e.g., `innodb_lock_wait_timeout = 50s`), abort it automatically.

### Approach B: Deadlock Prevention (Timestamp-Based)
Assign every transaction a unique **timestamp $TS(T_i)$** when it starts (smaller $TS$ = **older** transaction; larger $TS$ = **younger** transaction). When $T_i$ requests a lock held by $T_j$:

| Scheme | Type | If $T_i$ is **Older** ($TS(T_i) < TS(T_j)$) | If $T_i$ is **Younger** ($TS(T_i) > TS(T_j)$) |
| :--- | :--- | :--- | :--- |
| **Wait-Die** | Non-Preemptive | $T_i$ **Waits** for $T_j$ | $T_i$ **Dies** (aborts & restarts with *same* $TS$) |
| **Wound-Wait** | Preemptive | $T_i$ **Wounds** $T_j$ ($T_j$ aborts & restarts) | $T_i$ **Waits** for $T_j$ |

> [!tip] Easy Memory Trick
> * Both schemes **preserve the original timestamp** on restart so an aborted transaction eventually becomes the oldest and never starves.
> * **Wait-Die:** *Older waits, younger dies.* (Edges only point Older $\rightarrow$ Younger $\implies$ no cycles!)
> * **Wound-Wait:** *Older wounds younger, younger waits.* (Edges only point Younger $\rightarrow$ Older $\implies$ no cycles!)

---

## Quick-Reference Cheat Sheet

| Concept | Core Rule / Takeaway |
| :--- | :--- |
| **S vs. X Locks** | Multiple $S$-locks are compatible; $X$-locks conflict with everything. |
| **Basic 2PL** | Growing phase (acquire only) $\rightarrow$ Shrinking phase (release only). Guarantees Conflict Serializability. |
| **Strict 2PL** | Hold all $X$-locks until `COMMIT`/`ABORT`. Prevents cascading rollbacks. |
| **Next-Key Lock** | Record Lock + Gap Lock; prevents **Phantom Reads** on B+ Tree ranges. |
| **Deadlock Detection** | Cycle in **Wait-For Graph** $\implies$ abort victim transaction. |
| **Deadlock Prevention** | **Wait-Die** (older waits, younger dies) / **Wound-Wait** (older wounds, younger waits). |

---

**Previous Chapter:** [[03 - Concurrency Problems & Isolation Levels]]
**Next Chapter:** [[05 - Timestamp Ordering, Optimistic Control & MVCC]] *(Timestamp-Based Protocols, Optimistic Concurrency Control, and Multi-Version Concurrency Control).*

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[02 - Index Data Structures]] — How B+ Tree leaf ordering enables Gap & Next-Key Locks
- [[04 - InnoDB Storage Engine Internals]] — InnoDB row-level and Next-Key locking
- [[04 - Distributed Consistency, Transactions & Systems]] — Lock blocking risks during 2PC coordinator crashes
<!-- DBMS-LINKS-END -->
