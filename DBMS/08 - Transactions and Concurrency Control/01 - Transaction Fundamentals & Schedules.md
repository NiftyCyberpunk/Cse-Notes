# Transaction Fundamentals & Schedules

> [!abstract] Chapter Goal
> Build the foundational vocabulary for the entire unit: understand what a **transaction** is, what **ACID** guarantees a DBMS must uphold, how a transaction moves through its **lifecycle states**, and how multiple transactions are modeled on a **schedule**.

> [!info] Running Example (Chapters 1–3)
> Throughout these chapters, we will use a classic bank-transfer scenario on `accounts(id, balance)`:
> * **Transaction $T_1$:** Transfer $500$ from Account `A` (initial balance $2000$) to Account `B` (initial balance $1000$).
> * **Transaction $T_2$:** Read the combined total balance of `A` and `B` (should always equal $3000$).

---

## 1. What is a Transaction?

A **Transaction** is a **single logical unit of work** made up of one or more database operations (`READ`, `WRITE`, `INSERT`, `UPDATE`, `DELETE`) that must execute as an indivisible whole.

### SQL Boundaries
```sql
BEGIN TRANSACTION;
  UPDATE accounts SET balance = balance - 500 WHERE id = 'A';
  UPDATE accounts SET balance = balance + 500 WHERE id = 'B';
COMMIT; -- (or ROLLBACK if an error occurs)
```

### Abstract Operation Model
In DBMS theory, we strip away SQL syntax and represent a transaction using four primitive operations:
* $R_i(X)$: Transaction $T_i$ **reads** data item $X$ from the database into local memory.
* $W_i(X)$: Transaction $T_i$ **writes** its local value of $X$ back to the database.
* $C_i$: Transaction $T_i$ **commits** (makes all its changes permanent).
* $A_i$: Transaction $T_i$ **aborts / rolls back** (undoes all its changes).

For our bank transfer $T_1$:
$$T_1: R_1(A),\; A = A - 500,\; W_1(A),\; R_1(B),\; B = B + 500,\; W_1(B),\; C_1$$

---

## 2. ACID Properties

To guarantee data integrity despite **system crashes** and **concurrent users**, every relational database transaction must satisfy the four **ACID** properties.

| Property | Core Meaning | Bank Transfer Example | Enforced By |
| :--- | :--- | :--- | :--- |
| **A — Atomicity** | **"All or nothing."** Either *all* operations of a transaction succeed, or *none* of them take effect. | If the server crashes after deducting $500$ from `A` but before crediting `B`, the deduction on `A` is **undone**. | **Recovery Manager** (Undo Logs) |
| **C — Consistency** | A transaction must take the database from one **valid state** to another, preserving all constraints and business rules. | Total money ($A + B = 3000$) is the same before and after $T_1$. | **Application Logic + DBMS Constraints** (PK, FK, `CHECK`) |
| **I — Isolation** | Concurrent transactions must execute as if they were running **alone**—intermediate, uncommitted states must not leak. | $T_2$ checking `A + B` must see either $3000$ (before) or $3000$ (after)—never $2500$ mid-transfer! | **Concurrency Control Manager** (Locks / MVCC) |
| **D — Durability** | Once a transaction **commits**, its changes are **permanent** and survive power loss or crashes. | Once `COMMIT` returns success, the $500$ transfer is safely persisted on disk even if the server crashes 1 ms later. | **Recovery Manager** (Write-Ahead Logging / Redo Logs) |

> [!tip] Exam Memory Hook
> * **A & D** protect against **Failures / Crashes** (Recovery Manager).
> * **I** protects against **Concurrency Bugs** (Concurrency Control Manager).
> * **C** is the **end goal** achieved when A, I, D, and schema/app constraints all work together.

---

## 3. Transaction States

From the moment a transaction starts until it finishes, it moves through a well-defined **state machine**:

```text
                       ┌────────────────────┐
              ┌───────►│ Partially Committed│────────┐
              │        └────────────────────┘        │ (Changes flushed to disk)
              │ (Last op         │                   ▼
              │  executed)       │ (Crash/Error) ┌───────────┐
  ┌────────┐  │                  ▼               │ Committed │
  │ Active ├──┼───────────►┌────────┐            └─────┬─────┘
  └────────┘  │ (Error/    │ Failed │                  │
              │  Abort)    └───┬────┘                  │
                               │ (Undo changes)        │
                               ▼                       ▼
                          ┌─────────┐           ┌────────────┐
                          │ Aborted ├──────────►│ Terminated │
                          └─────────┘           └────────────┘
```

### The Six States Explained
1. **Active:** The initial state. The transaction is currently executing its `READ` and `WRITE` operations.
2. **Partially Committed:** The final statement of the transaction has executed, and the results are in memory buffers—but **not yet permanently flushed to disk**. It can still fail if a crash or constraint check error occurs here.
3. **Committed:** All changes have been safely written to stable storage (log/disk). The transaction has succeeded and **cannot be rolled back**.
4. **Failed:** Normal execution can no longer proceed (due to a hardware crash, deadlock victim selection, constraint violation, or user `ROLLBACK`).
5. **Aborted:** All changes made by the transaction have been **undone (rolled back)**, restoring the database to its state prior to the transaction. From here, the DBMS either **restarts** the transaction (if it failed due to a deadlock/system error) or **kills** it (if it failed due to bad user input).
6. **Terminated:** The final state after either `Committed` or `Aborted`—the transaction leaves the system and releases all resources.

---

## 4. Schedules

When multiple transactions run in a database, a **Schedule** $S$ is the **chronological sequence** of operations from a set of transactions $\{T_1, T_2, \dots, T_n\}$.

### Two Mandatory Rules for Any Valid Schedule
1. $S$ must contain **all** operations of every transaction in the set.
2. The **relative order** of operations *within* each individual transaction $T_i$ must be preserved in $S$. *(If $R_1(A)$ comes before $W_1(A)$ in $T_1$, it must come before $W_1(A)$ in $S$.)*

### Complete Schedule
A schedule is **complete** if every transaction in it ends with either a **Commit ($C_i$)** or an **Abort ($A_i$)**.

---

## 5. Serial and Concurrent Schedules

### Serial Schedule
* Transactions execute **one after another** with **zero interleaving**.
* Every operation of $T_1$ finishes before $T_2$ starts (or vice versa).
* For $n$ transactions, there are **$n!$** possible serial schedules.
* **Pros:** Always preserves database consistency (if each transaction is individually consistent).
* **Cons:** **Terrible throughput and CPU/I/O utilization.** While $T_1$ waits on a slow disk read, the CPU sits completely idle even though $T_2$ is ready to run!

### Concurrent (Non-Serial / Interleaved) Schedule
* Operations from multiple transactions are **interleaved** over time.
* **Pros:** **High throughput and low response time**—while $T_1$ waits on disk I/O, $T_2$ uses the CPU; short queries don't get stuck behind massive batch jobs.
* **Cons:** Careless interleaving can **corrupt data** or produce inconsistent reads!

> [!example] Serial vs. Concurrent Schedule (Bank Transfer)
> **Serial Schedule ($T_1$ then $T_2$):**
> | Time | $T_1$ (Transfer $500$) | $T_2$ (Read Total) |
> | :---: | :--- | :--- |
> | 1 | $R_1(A)$ *(2000)* | |
> | 2 | $W_1(A)$ *(1500)* | |
> | 3 | $R_1(B)$ *(1000)* | |
> | 4 | $W_1(B)$ *(1500)* | |
> | 5 | $C_1$ | |
> | 6 | | $R_2(A)$ *(1500)* |
> | 7 | | $R_2(B)$ *(1500)* |
> | 8 | | $C_2$ *(Total = 3000 ✓)* |
>
> **Bad Concurrent Schedule (Interleaved):**
> | Time | $T_1$ (Transfer $500$) | $T_2$ (Read Total) |
> | :---: | :--- | :--- |
> | 1 | $R_1(A)$ *(2000)* | |
> | 2 | $W_1(A)$ *(1500)* | |
> | 3 | | $R_2(A)$ *(1500)* |
> | 4 | | $R_2(B)$ *(1000)* |
> | 5 | | $C_2$ *(Total = 2500 ✗ — $500 vanished!)* |
> | 6 | $R_1(B)$ *(1000)* | |
> | 7 | $W_1(B)$ *(1500)* | |
> | 8 | $C_1$ | |

> [!tip] Bridge to Chapter 2
> We want the **speed of concurrent schedules** with the **safety of serial schedules**. That exact goal is called **Serializability**—the core topic of [[02 - Serializability & Recoverability]].

---

## Quick-Reference Cheat Sheet

| Concept | Core Takeaway |
| :--- | :--- |
| **Transaction** | Indivisible logical unit of work (`BEGIN` $\rightarrow$ `COMMIT`/`ROLLBACK`). |
| **ACID** | **A**tomicity (all/nothing), **C**onsistency (valid states), **I**solation (no interference), **D**urability (survives crashes). |
| **States** | `Active` $\rightarrow$ `Partially Committed` $\rightarrow$ `Committed` (or `Failed` $\rightarrow$ `Aborted`) $\rightarrow$ `Terminated`. |
| **Serial Schedule** | No interleaving; $n!$ possible orders; always safe, poor throughput. |
| **Concurrent Schedule** | Interleaved operations; high throughput, requires concurrency control to stay safe. |

---

**Next Chapter:** [[02 - Serializability & Recoverability]] *(Conflict Serializability, Precedence Graphs, View Serializability, and Recoverable/Cascadeless/Strict schedules).*

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[01 - Introduction to DBMS]] — Why file systems fail atomicity & concurrent access
- [[07 - Prepared Statements & SQL Transactions]] — SQL TCL commands (BEGIN, COMMIT, ROLLBACK, SAVEPOINT)
- [[03 - Logging & Crash Recovery]] — How Undo/Redo WAL enforces Atomicity and Durability
- [[04 - Distributed Consistency, Transactions & Systems]] — Extending ACID across shards (Distributed Transactions)
<!-- DBMS-LINKS-END -->
