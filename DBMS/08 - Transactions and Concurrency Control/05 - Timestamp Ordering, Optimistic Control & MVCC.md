# 05 - Timestamp Ordering, Optimistic Control & MVCC

> [!abstract] Chapter Goal
> Explore the major alternatives to blocking locks ([[04 - Lock-Based Concurrency Control & Deadlocks]]): **Timestamp-Based Protocols** (lock-free, deadlock-free ordering), **Optimistic Concurrency Control** (validate at commit), and **MVCC**—the engine powering modern databases like PostgreSQL and MySQL InnoDB so **readers never block writers**.

---

## 1. Timestamp-Based Protocols (TBO)

Instead of using locks to decide serialization order dynamically at runtime, **Timestamp Ordering** assigns every transaction $T_i$ a unique, monotonically increasing **timestamp** $TS(T_i)$ the moment it starts.

* **Core Goal:** Force the schedule to be conflict-equivalent to the exact **timestamp order** ($T_1 \rightarrow T_2 \rightarrow \dots$).
* **Rule:** If a transaction tries to read or write a data item "out of order" (violating timestamp order), it is **immediately aborted and restarted** with a brand-new, larger timestamp.

### Metadata Stored per Data Item $X$
* **`R-TS(X)` (Read Timestamp):** The largest timestamp of any transaction that has successfully **read** $X$.
* **`W-TS(X)` (Write Timestamp):** The largest timestamp of any transaction that has successfully **written** $X$.

### Basic Timestamp Ordering (BTO) Rules

#### 1. When $T_i$ issues `READ(X)`:
* If $TS(T_i) < \text{W-TS}(X)$:
  * A *younger* transaction already overwrote $X$! $T_i$ is too late $\implies$ **Abort & Restart $T_i$**.
* Otherwise ($TS(T_i) \ge \text{W-TS}(X)$):
  * **Allow Read**, and update $\text{R-TS}(X) = \max(\text{R-TS}(X),\; TS(T_i))$.

#### 2. When $T_i$ issues `WRITE(X)`:
* If $TS(T_i) < \text{R-TS}(X)$:
  * A *younger* transaction already read the old value of $X$! Overwriting it now would invalidate their read $\implies$ **Abort & Restart $T_i$**.
* If $TS(T_i) < \text{W-TS}(X)$:
  * A *younger* transaction already wrote a newer value of $X$ $\implies$ **Abort & Restart $T_i$**.
* Otherwise:
  * **Allow Write**, and update $\text{W-TS}(X) = TS(T_i)$.

> [!tip] Thomas' Write Rule (Optimization for Blind Writes)
> In the `WRITE(X)` rule above, if $TS(T_i) \ge \text{R-TS}(X)$ **but** $TS(T_i) < \text{W-TS}(X)$, a younger transaction already overwrote $X$ and nobody read the intermediate value. Instead of aborting $T_i$, **Thomas' Write Rule** simply **ignores (skips) $T_i$'s obsolete write** and lets $T_i$ continue!
> *(This allows **View Serializable** schedules that are not Conflict Serializable.)*

### Pros & Cons of Timestamp Ordering
* **Pro (Deadlock-Free):** Transactions never wait for locks, so **deadlocks are impossible**!
* **Con (Starvation):** Long-running transactions may repeatedly abort and restart under heavy contention.
* **Con (Cascading Rollbacks):** Basic TBO is *not* cascadeless unless paired with a commit-wait buffer.

---

## 2. Optimistic Concurrency Control (OCC)

**Optimistic Concurrency Control** (also called **Validation-Based Protocol**) assumes that **conflicts between transactions are rare**. Instead of acquiring locks upfront, transactions run freely in a private workspace and only check for conflicts right before committing.

* **Core Mantra:** *"Execute first, check for conflicts at commit."*

### The Three Phases of OCC
1. **Read Phase (Execution):**
   * The transaction reads data from the database and performs all `WRITE`s on **private local copies** (nothing is written to the actual database yet).
   * Tracks its **Read Set** (items read) and **Write Set** (items modified).
2. **Validation Phase (Conflict Check):**
   * At `COMMIT` time, the DBMS checks whether any concurrently committed transaction modified items in this transaction's **Read Set** (or overlapped with its **Write Set**).
   * **If conflict detected:** **Abort** (simply discard the private workspace—zero undo logging needed!) and restart.
3. **Write Phase (Commit):**
   * If validation succeeds, apply all private local writes permanently to the database.

> [!example] Practical Application-Level OCC (Version Numbers)
> Even in SQL databases using locks, backend developers frequently implement OCC using a `version` column:
> ```sql
> -- 1. Read Phase
> SELECT balance, version FROM accounts WHERE id = 'A';
> -- returns balance = 2000, version = 5
>
> -- 2. Validation + Write Phase (Atomic check-and-set)
> UPDATE accounts
> SET balance = 1500, version = version + 1
> WHERE id = 'A' AND version = 5;
> -- If 0 rows affected -> Conflict! Retry the transaction.
> ```

### Pessimistic (2PL) vs. Optimistic (OCC)

| Feature | Pessimistic CC (2PL) | Optimistic CC (OCC) |
| :--- | :--- | :--- |
| **Assumption** | Conflicts are **frequent** | Conflicts are **rare** |
| **Mechanism** | Block via locks before accessing data | Private workspace + validate at commit |
| **Best Workload** | High-contention, write-heavy | **Read-heavy, low-contention** |
| **Failure Mode** | Waiting & **Deadlocks** | Wasted work & **Aborts/Retries** |

---

## 3. Multi-Version Concurrency Control (MVCC)

In pure locking (Strict 2PL), **readers block writers** and **writers block readers**. **MVCC** eliminates this bottleneck completely—it is the core architecture behind **PostgreSQL, MySQL InnoDB, Oracle, and SQL Server (RCSI)**.

### Core Idea
Instead of overwriting a row in place, **every `UPDATE` creates a brand-new physical version of that row**, while keeping the old version(s) around temporarily.

* **Golden Rule of MVCC:**
  * **Readers NEVER block Writers.**
  * **Writers NEVER block Readers.**
  * *(Writers still block other Writers on the same row via row locks!)*

### How MVCC Works Internally
Every row version is tagged with transaction visibility metadata (e.g., `xmin` = creating transaction ID, `xmax` = deleting/updating transaction ID in PostgreSQL; or Undo Log pointers in MySQL InnoDB).

1. **Taking a Snapshot:** When a transaction $T_i$ starts (or at each statement in `Read Committed`), it receives a **Snapshot**—a list of which transactions had already committed at that exact moment.
2. **Reading a Row:** When $T_i$ reads row `A`, it scans the version chain and picks the **latest committed version visible to its snapshot**—completely ignoring any uncommitted writes from concurrent transactions.
3. **Updating a Row:** Creates a new version of `A` tagged with $T_i$'s ID and marks the old version as expired for future transactions.
4. **Garbage Collection (`VACUUM` / Purge):** Once no active transaction's snapshot can see an old row version anymore, a background process (`VACUUM` in PostgreSQL, Purge thread in InnoDB) reclaims the dead space.

> [!info] Two Real-World MVCC Storage Designs
> * **PostgreSQL (Append-Only Heap Tuples):** Every `UPDATE` inserts a new full row version directly into the table heap tagged with `xmin`/`xmax`; `VACUUM` later cleans up dead tuples.
> * **MySQL InnoDB (In-Place Update + Undo Log Chains):** Updates overwrite the clustered index row in place and push the previous version into the **Undo Tablespace** linked via `DB_ROLL_PTR`; the background **Purge thread** reclaims old undo records.

> [!example] MVCC in Action (No Blocking!)
> 1. `A` initially has version $v_1$ (`balance = 2000`, committed by $T_0$).
> 2. $T_1$ starts an `UPDATE` changing `A` to `1500` $\implies$ creates version $v_2$ (`balance = 1500`, uncommitted by $T_1$).
> 3. Simultaneously, $T_2$ runs `SELECT balance FROM accounts WHERE id = 'A'`.
>    * Under **Strict 2PL:** $T_2$ would **block and wait** until $T_1$ commits.
>    * Under **MVCC:** $T_2$ sees $v_2$ is uncommitted, follows the version chain to $v_1$, and immediately reads **`2000`** with **zero locking and zero waiting**!

### MVCC & Snapshot Isolation
* Standard MVCC naturally implements **Snapshot Isolation** (used for `Repeatable Read` in PostgreSQL): every transaction reads from a consistent point-in-time snapshot of the database.
* **Limitation:** Pure Snapshot Isolation prevents Dirty Reads, Non-Repeatable Reads, and Phantom Reads—but still allows **Write Skew** (from [[03 - Concurrency Problems & Isolation Levels]]).
* **Full Serializability (SSI):** PostgreSQL's `Serializable` level adds **Serializable Snapshot Isolation (SSI)**—tracking read/write dependency cycles across snapshots and aborting one transaction if a Write Skew cycle forms.

---

## Master Unit Cheat Sheet (Chapters 1–5)

| Chapter | Core Concepts | Key Takeaway |
| :--- | :--- | :--- |
| **Ch. 1: Foundations** | Transaction, ACID, States, Serial vs. Concurrent Schedules | ACID guarantees safety; concurrent schedules maximize throughput. |
| **Ch. 2: Schedule Proofs** | Conflict/View Serializability, Precedence Graph, Strictness | Acyclic Precedence Graph = Conflict Serializable; Strict schedules prevent dirty reads & cascading rollbacks. |
| **Ch. 3: Anomalies & SQL** | Dirty/Non-Repeatable/Phantom Read, Lost Update, Write Skew, 4 Isolation Levels | Higher isolation prevents more anomalies at the cost of lower concurrency. |
| **Ch. 4: Locking & Deadlocks** | S/X Locks, 2PL, Strict 2PL, Gap/Next-Key Locks, Wait-For Graph, Wait-Die/Wound-Wait | Strict 2PL guarantees serializability + strictness; Next-Key locks stop phantoms; WFG detects deadlocks. |
| **Ch. 5: Modern CC** | Timestamp Ordering, OCC, MVCC | TBO is deadlock-free; OCC validates at commit; **MVCC** keeps multiple row versions so readers never block writers. |

---

**Previous Chapter:** [[04 - Lock-Based Concurrency Control & Deadlocks]]
**Unit Complete!** Return to [[01 - Transaction Fundamentals & Schedules]] for revision.

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[03 - Logging & Crash Recovery]] — How InnoDB uses Undo Logs for both rollback and MVCC
- [[04 - InnoDB Storage Engine Internals]] — DB_TRX_ID, DB_ROLL_PTR & Purge thread in InnoDB
- [[03 - Redis Internals & Distributed Architecture]] — Optimistic locking in Redis using WATCH / MULTI / EXEC
- [[02 - Document & Search Engine Internals]] — Document-level MVCC in MongoDB WiredTiger
<!-- DBMS-LINKS-END -->
