# Concurrency Problems & Isolation Levels

> [!abstract] Chapter Goal
> Bridge the gap between theoretical schedule proofs ([[02 - Serializability & Recoverability]]) and real-world SQL databases by mastering the **5 Concurrency Anomalies** and the **4 SQL Isolation Levels** designed to prevent them.

> [!info] Running Example Table (Continued)
> We continue with `accounts(id, balance)` (initial: `A = 2000`, `B = 1000`), plus range queries like `SELECT COUNT(*) FROM accounts WHERE balance > 1000`.

---

## 1. Concurrency Problems (Read & Write Anomalies)

When a database relaxes strict serializability to improve throughput, concurrent transactions can interfere with each other and produce **five classic anomalies**.

---

### 1. Dirty Read (Write–Read / WR Anomaly)
A transaction reads **uncommitted data** written by another transaction that later **aborts (rolls back)**.

| Time | $T_1$ | $T_2$ |
| :---: | :--- | :--- |
| 1 | $W_1(A = 1500)$ *(uncommitted)* | |
| 2 | | $R_2(A)$ $\rightarrow$ reads **1500** *(Dirty Read!)* |
| 3 | $A_1$ *(Rollback: $A$ reverts to 2000)* | |
| 4 | | $C_2$ *(acted on 1500, which never existed!)* |

---

### 2. Non-Repeatable Read (Read–Write / RW Anomaly)
A transaction reads the **same row twice** and gets **different values** because another transaction **updated (or deleted) and committed** that row in between.

| Time | $T_1$ | $T_2$ |
| :---: | :--- | :--- |
| 1 | $R_1(A)$ $\rightarrow$ reads **2000** | |
| 2 | | $W_2(A = 1500),\; C_2$ *(Committed!)* |
| 3 | $R_1(A)$ $\rightarrow$ reads **1500** *(Changed!)* | |

---

### 3. Phantom Read
A transaction executes the **same range query (`WHERE` condition) twice** and gets a **different set of rows** because another transaction **inserted (or deleted) and committed** rows matching that `WHERE` clause in between.

| Time | $T_1$ | $T_2$ |
| :---: | :--- | :--- |
| 1 | `SELECT COUNT(*) FROM accounts WHERE balance > 1000` $\rightarrow$ **1 row** (`A`) | |
| 2 | | `INSERT INTO accounts VALUES ('C', 5000); COMMIT;` |
| 3 | `SELECT COUNT(*) FROM accounts WHERE balance > 1000` $\rightarrow$ **2 rows** (`A`, `C`) *(Phantom!)* | |

> [!tip] Non-Repeatable Read vs. Phantom Read
> * **Non-Repeatable Read:** An **existing row's value** changes between two reads (`UPDATE`).
> * **Phantom Read:** **New rows appear (or vanish)** in a range query (`INSERT` / `DELETE`). Row-level locks alone cannot lock rows that *don't exist yet*!

---

### 4. Lost Update (Write–Write / WW Anomaly)
Two transactions read the same value, compute a new value independently, and write it back—the **second write silently overwrites the first write**.

| Time | $T_1$ (Deposit $+500$) | $T_2$ (Deposit $+200$) |
| :---: | :--- | :--- |
| 1 | $R_1(A)$ $\rightarrow$ 2000 | |
| 2 | | $R_2(A)$ $\rightarrow$ 2000 |
| 3 | $W_1(A = 2500),\; C_1$ | |
| 4 | | $W_2(A = 2200),\; C_2$ *(Overwrites $T_1$'s $+500$!)* |

*Expected balance:* $2700$. *Actual balance:* $2200$ ($T_1$'s update was **lost**).

---

### 5. Write Skew
A subtle, multi-row anomaly that happens even under **Snapshot Isolation** (when two transactions read an overlapping set of rows, check a shared invariant, and then **update different rows**, breaking the invariant).

> [!example] Classic Write Skew (Minimum Combined Balance Rule)
> **Business Rule:** A user's combined balance across `A` and `B` must stay $\ge 1000$. Currently `A = 1000`, `B = 1000` (Total = $2000$).
>
> | Time | $T_1$ (Withdraw $1000$ from `A`) | $T_2$ (Withdraw $1000$ from `B`) |
> | :---: | :--- | :--- |
> | 1 | Reads `A + B = 2000` ($\ge 1000$ ✓) | |
> | 2 | | Reads `A + B = 2000` ($\ge 1000$ ✓) |
> | 3 | `UPDATE accounts SET balance = 0 WHERE id = 'A'; COMMIT;` | |
> | 4 | | `UPDATE accounts SET balance = 0 WHERE id = 'B'; COMMIT;` |
>
> **Result:** Both transactions modified **different rows** (`A` vs. `B`), so row-level write locks never conflicted—yet the final total is **$0$**, violating the business rule!

---

## 2. SQL Isolation Levels

The SQL-92 standard defines **four Isolation Levels** to let developers trade **strict correctness** for **higher concurrency/performance**.

```sql
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
```

### The 4 Isolation Levels (Weakest $\rightarrow$ Strongest)

1. **Read Uncommitted** *(Weakest, fastest)*
   * Allows transactions to read uncommitted changes from other transactions.
   * **Prevents:** Nothing (all anomalies possible).
   * **Use case:** Rarely used; approximate analytics where dirty data is acceptable.

2. **Read Committed** *(Default in PostgreSQL, Oracle, SQL Server)*
   * Guarantees you **only read committed data** (eliminates Dirty Reads).
   * However, each individual `SELECT` statement sees the latest committed snapshot, so two `SELECT`s inside the same transaction can return different results.
   * **Prevents:** Dirty Reads.
   * **Allows:** Non-Repeatable Reads, Phantom Reads, Write Skew.

3. **Repeatable Read** *(Default in MySQL InnoDB)*
   * Guarantees that if you read a row once, reading it again inside the same transaction returns the **exact same value**.
   * **Prevents:** Dirty Reads, Non-Repeatable Reads *(and in MVCC engines like PostgreSQL & InnoDB, also prevents Lost Updates and most Phantom Reads!)*.
   * **Allows:** Phantom Reads (per SQL-92 standard), Write Skew.

4. **Serializable** *(Strongest, slowest)*
   * Guarantees that concurrent transactions produce the **exact same result as if they ran one-by-one (serially)**.
   * **Prevents:** **All anomalies** (Dirty Read, Non-Repeatable Read, Phantom Read, Lost Update, Write Skew).
   * **Cost:** Higher lock contention, more deadlocks, or serialization-failure retries (`ERROR: could not serialize access`).

---

## 3. The Classic Isolation Level Matrix

### SQL-92 Standard Matrix

| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read | Write Skew |
| :--- | :---: | :---: | :---: | :---: |
| **Read Uncommitted** | Possible | Possible | Possible | Possible |
| **Read Committed** | **Prevented** | Possible | Possible | Possible |
| **Repeatable Read** | **Prevented** | **Prevented** | Possible* | Possible |
| **Serializable** | **Prevented** | **Prevented** | **Prevented** | **Prevented** |

> [!note] Real-World Engine Caveat (PostgreSQL & MySQL InnoDB)
> Both **PostgreSQL** and **MySQL InnoDB** implement `Repeatable Read` stronger than the SQL-92 minimum:
> * **PostgreSQL** uses **MVCC Snapshot Isolation** (prevents Phantom Reads, but still allows **Write Skew**—you need `Serializable` / SSI to stop Write Skew).
> * **MySQL InnoDB** uses **MVCC + Next-Key Locks** (prevents Phantom Reads for locking reads).
> * **PostgreSQL** treats `Read Uncommitted` identically to `Read Committed` (it never allows Dirty Reads).

---

## Quick-Reference Cheat Sheet

| Anomaly | Root Cause | Minimum Level to Prevent |
| :--- | :--- | :--- |
| **Dirty Read** | Reading uncommitted writes | `Read Committed` |
| **Non-Repeatable Read** | Re-reading a row modified by a committed `UPDATE` | `Repeatable Read` |
| **Phantom Read** | Re-running a range query after a committed `INSERT`/`DELETE` | `Serializable` *(or MVCC Repeatable Read)* |
| **Lost Update** | Two concurrent read-modify-write cycles on the same row | `Repeatable Read` in PostgreSQL (Snapshot Isolation); in **MySQL InnoDB**, plain `SELECT` + `UPDATE` still loses updates—use `SELECT ... FOR UPDATE`, atomic `SET x = x + 1`, or OCC version checks |
| **Write Skew** | Two transactions read shared state, update *different* rows | `Serializable` |

---

**Previous Chapter:** [[02 - Serializability & Recoverability]]
**Next Chapter:** [[04 - Lock-Based Concurrency Control & Deadlocks]] *(how databases actually enforce these isolation levels using S/X Locks, 2PL, Strict 2PL, Gap/Next-Key Locks, and Deadlock handling).*

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[07 - Prepared Statements & SQL Transactions]] — Setting SQL isolation levels in practice
- [[04 - InnoDB Storage Engine Internals]] — How InnoDB implements Repeatable Read with MVCC + Next-Key Locks
- [[02 - Database Replication]] — Replication lag anomalies vs. single-node isolation anomalies
<!-- DBMS-LINKS-END -->
