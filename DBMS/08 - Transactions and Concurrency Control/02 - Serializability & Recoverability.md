# Serializability & Recoverability

> [!abstract] Chapter Goal
> Learn how to mathematically prove whether an interleaved schedule from [[01 - Transaction Fundamentals & Schedules]] is **correct** (via **Conflict** and **View Serializability**) and **safe against crashes/aborts** (via **Recoverable**, **Cascadeless**, and **Strict** schedules).

---

## 1. Conflict Serializability

A concurrent schedule $S$ is **Serializable** if its final effect on the database is guaranteed to be identical to some **serial schedule**. The most practical, widely used form of serializability is **Conflict Serializability**.

### What Are Conflicting Operations?
Two operations $O_1$ and $O_2$ in a schedule **conflict** if and only if all **three** conditions hold:
1. They belong to **different transactions** ($T_i \neq T_j$).
2. They access the **same data item** ($X$).
3. **At least one** of them is a **Write** operation.

| Pair | Conflicting? | Type |
| :--- | :---: | :--- |
| $R_i(X)$ and $R_j(X)$ | **No** | Read-Read (order doesn't matter) |
| $R_i(X)$ and $W_j(X)$ | **Yes** | Read-Write (RW conflict) |
| $W_i(X)$ and $R_j(X)$ | **Yes** | Write-Read (WR conflict) |
| $W_i(X)$ and $W_j(X)$ | **Yes** | Write-Write (WW conflict) |

### Conflict Equivalence & Conflict Serializability
* **Conflict Equivalent:** Two schedules $S_1$ and $S_2$ are *conflict equivalent* if $S_1$ can be transformed into $S_2$ by repeatedly **swapping adjacent non-conflicting operations**.
* **Conflict Serializable:** A schedule $S$ is *conflict serializable* if it is conflict equivalent to **at least one serial schedule**.

---

## 2. Precedence Graph (Serialization Graph)

Instead of manually swapping operations, we use a **Precedence Graph** $G = (V, E)$ to test Conflict Serializability in polynomial time.

### Construction Algorithm
1. **Vertices ($V$):** Create one node for each transaction ($T_1, T_2, \dots, T_n$) in schedule $S$.
2. **Directed Edges ($E$):** Draw a directed edge **$T_i \rightarrow T_j$** whenever $T_i$ executes an operation **before** $T_j$ that **conflicts** with $T_j$'s operation on the same data item $X$:
   * $W_i(X)$ before $R_j(X)$
   * $R_i(X)$ before $W_j(X)$
   * $W_i(X)$ before $W_j(X)$
3. **Cycle Check (The Verdict):**
   * **No cycles (DAG):** $S$ **IS Conflict Serializable!** Any **topological sort** of the graph gives a valid equivalent serial order.
   * **Contains a cycle:** $S$ is **NOT Conflict Serializable**.

> [!example] Worked Example 1: Conflict Serializable Schedule
> Schedule $S_1$: $R_1(A),\; W_1(A),\; R_2(A),\; W_2(A),\; R_1(B),\; W_1(B),\; R_2(B),\; W_2(B)$
>
> * **Conflicts on $A$:** $T_1$ reads/writes $A$ before $T_2$ reads/writes $A$ $\implies$ edge **$T_1 \rightarrow T_2$**.
> * **Conflicts on $B$:** $T_1$ reads/writes $B$ before $T_2$ reads/writes $B$ $\implies$ edge **$T_1 \rightarrow T_2$**.
> * **Graph:** $T_1 \rightarrow T_2$ (Acyclic!).
> * **Verdict:** **Conflict Serializable**, equivalent to serial order **$T_1 \rightarrow T_2$**.

> [!example] Worked Example 2: Non-Conflict Serializable (Our Bad Bank Transfer)
> Schedule $S_2$: $R_1(A),\; W_1(A),\; R_2(A),\; R_2(B),\; R_1(B),\; W_1(B)$
>
> * **Conflicts on $A$:** $W_1(A)$ before $R_2(A)$ $\implies$ edge **$T_1 \rightarrow T_2$**.
> * **Conflicts on $B$:** $R_2(B)$ before $W_1(B)$ $\implies$ edge **$T_2 \rightarrow T_1$**.
> * **Graph:** $T_1 \leftrightarrow T_2$ (**Cycle detected!**).
> * **Verdict:** **NOT Conflict Serializable.**

---

## 3. View Serializability

**View Serializability** is a looser, more general definition of correctness than Conflict Serializability.

### View Equivalence (3 Conditions)
Two schedules $S_1$ and $S_2$ (over the same transactions) are **view equivalent** if for every data item $X$:
1. **Initial Read:** If $T_i$ reads the initial value of $X$ in $S_1$, then $T_i$ must also read the initial value of $X$ in $S_2$.
2. **Updated Read (Read-From):** If $T_j$ reads a value of $X$ written by $T_i$ in $S_1$, then $T_j$ must also read $X$ written by $T_i$ in $S_2$.
3. **Final Write:** If $T_k$ performs the final write on $X$ in $S_1$, then $T_k$ must also perform the final write on $X$ in $S_2$.

A schedule $S$ is **View Serializable** if it is view equivalent to some serial schedule.

### Conflict vs. View Serializability
* **Every Conflict Serializable schedule is View Serializable**, but the reverse is **not** always true.
* **The Blind Write Rule:** A schedule that is **View Serializable** but **NOT Conflict Serializable** *must* contain a **Blind Write**—a transaction writing $W_i(X)$ without ever reading $R_i(X)$ first.
* **Complexity:** Testing Conflict Serializability is fast ($O(V + E)$), whereas testing View Serializability is **NP-Complete**—which is why real DBMSs enforce Conflict Serializability.

> [!example] View Serializable, Not Conflict Serializable (Blind Writes)
> Schedule $S$: $R_1(A),\; W_2(A),\; W_1(A),\; W_3(A)$
> * Precedence graph has $T_1 \rightarrow T_2$ (from $R_1(A)$ before $W_2(A)$) and $T_2 \rightarrow T_1$ (from $W_2(A)$ before $W_1(A)$) $\implies$ **Cycle (Not Conflict Serializable)**.
> * However, check View Equivalence with serial schedule **$T_1 \rightarrow T_2 \rightarrow T_3$**:
>   1. Initial read of $A$: $T_1$ in both.
>   2. Updated reads: none.
>   3. Final write of $A$: $T_3$ in both.
> * **Verdict:** **View Serializable!** ($W_2(A)$ and $W_3(A)$ are blind writes.)

---

## 4. Recoverable Schedules

Serializability assumes all transactions commit. **Recoverability** asks: *What happens if a transaction **aborts** partway through?*

### Definition
A schedule $S$ is **Recoverable** if, whenever transaction $T_j$ reads a data item $X$ written by $T_i$ ($W_i(X)$ followed by $R_j(X)$), **$T_i$ commits before $T_j$ commits** ($C_i$ before $C_j$).

> [!danger] Irrecoverable Schedule (Data Corruption!)
> $$W_1(A),\; R_2(A),\; C_2,\; A_1$$
> 1. $T_1$ writes $A$, and $T_2$ reads that uncommitted value (**Dirty Read**).
> 2. $T_2$ **commits** ($C_2$)—its results are now permanent and cannot be undone!
> 3. $T_1$ **aborts** ($A_1$). Now $T_2$ has committed based on phantom data that never existed. **Irrecoverable!**

---

## 5. Cascading Rollback

Even if a schedule is **Recoverable**, allowing uncommitted reads creates a major operational problem: **Cascading Rollback (Cascading Abort)**.

### Example
$$W_1(A),\; R_2(A),\; W_2(B),\; R_3(B),\; A_1$$
* Because $T_2$ read $A$ from $T_1$, when $T_1$ aborts ($A_1$), **$T_2$ is forced to abort** ($A_2$).
* Because $T_3$ read $B$ from $T_2$, $T_2$'s abort forces **$T_3$ to abort** ($A_3$).
* A single failure triggers a **domino effect** of rollbacks, wasting huge amounts of completed work!

---

## 6. Cascadeless Schedules (ACA)

A schedule is **Cascadeless** (or **Avoids Cascading Aborts / ACA**) if every transaction reads **only committed data**.

### Rule
Whenever $T_j$ reads a data item $X$ written by $T_i$, **$T_i$ must commit before $T_j$ reads $X$**:
$$W_i(X) \dots C_i \dots R_j(X)$$

* **Benefit:** Completely eliminates **Dirty Reads** and **Cascading Rollbacks**.
* Every Cascadeless schedule is automatically **Recoverable**.

---

## 7. Strict Schedules

A schedule is **Strict** if no transaction can **read OR write** a data item $X$ modified by $T_i$ until $T_i$ has either **committed or aborted**.

### Rule
Whenever $T_i$ writes $X$, **$T_i$ must commit ($C_i$) or abort ($A_i$) before** any other transaction $T_j$ can perform $R_j(X)$ or $W_j(X)$:
$$W_i(X) \dots (C_i \text{ or } A_i) \dots R_j(X) / W_j(X)$$

* **Why Databases Love Strict Schedules:** Undo recovery becomes trivial—if $T_i$ aborts, the DBMS simply restores the **before-image** of $X$ without worrying about accidentally overwriting a newer write made by $T_j$!
* Real-world **Strict 2PL** (covered in [[04 - Lock-Based Concurrency Control & Deadlocks]]) guarantees **both** Conflict Serializability and Strictness.

---

## The Recoverability Hierarchy

$$\text{Strict} \subset \text{Cascadeless (ACA)} \subset \text{Recoverable} \subset \text{All Schedules}$$

> [!note] Independence from Serializability
> **Serializability** and **Recoverability** are two *independent* properties! A schedule can be Conflict Serializable yet Irrecoverable (e.g., $W_1(A), R_2(A), C_2, A_1$), or Strict yet Non-Serializable. A good DBMS concurrency protocol guarantees **both**.

---

## Quick-Reference Cheat Sheet

| Property | Exact Rule / Test |
| :--- | :--- |
| **Conflicting Ops** | Different transactions, same item $X$, at least one `WRITE` (RW, WR, WW). |
| **Conflict Serializable** | Precedence Graph has **no cycles** (topological sort = serial order). |
| **View Serializable** | Same Initial Read, Read-From, and Final Write as a serial schedule (NP-Complete). |
| **Recoverable** | If $T_j$ reads from $T_i$: **$C_i$ before $C_j$**. |
| **Cascadeless (ACA)** | If $T_j$ reads from $T_i$: **$C_i$ before $R_j(X)$** (no dirty reads). |
| **Strict** | If $T_i$ writes $X$: **$C_i / A_i$ before $R_j(X)$ AND $W_j(X)$**. |

---

**Previous Chapter:** [[01 - Transaction Fundamentals & Schedules]]
**Next Chapter:** [[03 - Concurrency Problems & Isolation Levels]] *(Dirty Read, Non-Repeatable Read, Phantom Read, Lost Update, Write Skew, and the 4 SQL Isolation Levels).*

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[03 - Logging & Crash Recovery]] — Why strict schedules simplify Undo recovery
<!-- DBMS-LINKS-END -->
