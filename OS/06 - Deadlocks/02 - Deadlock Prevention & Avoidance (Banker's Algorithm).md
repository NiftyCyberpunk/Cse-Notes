---
unit: "06 - Deadlocks"
chapter: 2
title: "Deadlock Prevention & Avoidance (Banker's Algorithm)"
tags:
  - os
  - deadlocks
  - deadlock-prevention
  - deadlock-avoidance
  - bankers-algorithm
  - safe-state
  - computer-science
  - study-notes
status: complete
---

# Deadlock Prevention & Avoidance (Banker's Algorithm)

> [!abstract] Chapter Overview
> Rather than waiting for a deadlock to happen, an OS can proactively stop it in two ways: **Deadlock Prevention** (structurally breaking one of the 4 Coffman conditions) or **Deadlock Avoidance** (dynamically checking every resource request to ensure the system stays in a **Safe State**). This chapter covers both strategies in detail, culminating in a full worked trace of **Banker's Algorithm**.

**Previous Chapter:** [[01 - Deadlock Fundamentals, Conditions & Resource Allocation Graph]]

---

## 1. Deadlock Prevention

Recall from Chapter 1 that a deadlock occurs **if and only if** all four Coffman conditions hold simultaneously. **Deadlock Prevention** enforces strict rules so that **at least one** of these four conditions can *never* occur:

### 1. Breaking Mutual Exclusion
* **How:** Make resources **shareable** whenever possible (e.g., read-only files can be accessed by multiple processes simultaneously).
* **Limitation:** **Cannot be eliminated in general.** Some resources are intrinsically non-shareable (e.g., a mutex lock, a printer, or a write-lock on a database).

### 2. Breaking Hold and Wait
* **Protocol A (All-or-Nothing):** Require a process to request and be allocated **all** of its required resources *before* it begins execution.
* **Protocol B (Release Before Request):** Allow a process to request new resources *only* when it currently holds **none** (it must release all currently held resources first).
* **Disadvantages:**
  * **Low Resource Utilization:** Resources may be allocated early and sit unused for a long time.
  * **Starvation:** A process needing several popular resources may wait forever.

### 3. Breaking No Preemption
* **How:** If a process holding some resources requests another resource that cannot be immediately allocated, **all resources currently held by that process are preempted (implicitly released)** and added back to the pool. The process restarts only when it can regain its old resources *and* the new one.
* **Limitation:** Only practical for resources whose state can be easily saved and restored later (e.g., **CPU registers** and **memory**). Cannot easily preempt a printer mid-page or a mutex lock mid-update.

### 4. Breaking Circular Wait *(Most Practical Approach)*
* **How:** Impose a **total ordering (numbering)** on all resource types: $F(R_1) < F(R_2) < \dots < F(R_m)$.
* **Rule:** Every process can request resources **only in strictly increasing order** of enumeration.
  * *Example:* If `Lock_A = 1` and `Lock_B = 2`, a process holding `Lock_B` is **forbidden** from requesting `Lock_A`.
* **Why it works:** A cycle requires at least one process to hold a higher-numbered resource while requesting a lower-numbered one—which is impossible under this rule.

---

## 2. Deadlock Avoidance: Safe vs. Unsafe States

**Deadlock Prevention** is rigid and often hurts system throughput. **Deadlock Avoidance** is more flexible: it requires each process to declare its **maximum possible resource needs** in advance. Before granting any request, the OS dynamically checks if the resulting state is **Safe**.

### Safe State & Safe Sequence
A state is **Safe** if the system can allocate resources to each process (up to its maximum) in some order and still avoid a deadlock.
* Formally, a system is in a safe state **if and only if** there exists a **Safe Sequence** $\langle P_1, P_2, \dots, P_n \rangle$ such that for each $P_i$, the remaining resources $P_i$ can still request can be satisfied by the **currently available resources** *plus* the resources held by all earlier processes $P_j$ ($j < i$).

```mermaid
flowchart TB
    subgraph ALL [All Possible System States]
        direction TB
        SAFE[Safe States<br/><i>Guaranteed NO Deadlock</i>]
        subgraph UNSAFE [Unsafe States]
            direction TB
            DL[Deadlock States<br/><i>Actually Deadlocked</i>]
        end
    end

    style SAFE fill:#2f855a,stroke:#22543d,color:#ffffff
    style UNSAFE fill:#c05621,stroke:#7b341e,color:#ffffff
    style DL fill:#c53030,stroke:#742a2a,color:#ffffff
```

> [!warning] Crucial Distinction: Unsafe $\neq$ Deadlock!
> * **Safe State** $\implies$ **No Deadlock** (guaranteed).
> * **Unsafe State** $\implies$ **Possibility of Deadlock** (not *necessarily* deadlocked right now, because processes might release resources early—but the OS can no longer *guarantee* deadlock won't happen).
> * **Goal of Deadlock Avoidance:** Simply ensure the system **never enters an Unsafe State**.

### Single-Instance Avoidance: RAG with Claim Edges
When every resource type has only **one instance**, we add a dashed **Claim Edge** ($P_i \dashrightarrow R_j$) to the Resource Allocation Graph indicating that $P_i$ *may* request $R_j$ in the future.
* When $P_i$ actually requests $R_j$, the claim edge converts to a **Request Edge**, and if granted, to an **Assignment Edge**.
* **Rule:** A request is granted **only if** converting the request edge to an assignment edge does **not** create a cycle in the RAG.

---

## 3. Banker's Algorithm (Multi-Instance Avoidance)

When resource types have **multiple instances**, the RAG claim-edge method no longer works. Instead, we use Edsger Dijkstra's **Banker's Algorithm** (named because a bank never allocates its cash in a way that it can no longer satisfy all its customers' maximum credit limits).

### Data Structures ($n$ Processes, $m$ Resource Types)
1. **`Available[m]`:** Vector of length $m$. `Available[j] = k` means $k$ instances of resource $R_j$ are currently free.
2. **`Max[n][m]`:** Matrix of size $n \times m$. `Max[i][j] = k` means process $P_i$ may request at most $k$ instances of $R_j$.
3. **`Allocation[n][m]`:** Matrix of size $n \times m$. `Allocation[i][j] = k` means $P_i$ currently holds $k$ instances of $R_j$.
4. **`Need[n][m]`:** Matrix of size $n \times m$. Remaining resources $P_i$ may still need to finish:
   $$\text{Need}[i][j] = \text{Max}[i][j] - \text{Allocation}[i][j]$$

---

### Part A: The Safety Algorithm
Checks whether the current system state is **Safe** (Time Complexity: $O(m \cdot n^2)$):
1. Initialize `Work = Available` (vector of length $m$) and `Finish[i] = false` for all $i = 0, \dots, n-1$.
2. Find an index $i$ such that:
   * `Finish[i] == false`, **AND**
   * `Need[i] <= Work`
   *(If no such $i$ exists, jump to Step 4).*
3. Pretend $P_i$ finishes and releases its resources:
   * `Work = Work + Allocation[i]`
   * `Finish[i] = true`
   * Go back to Step 2.
4. If `Finish[i] == true` for **all** $i$, the system is in a **Safe State**! Otherwise, it is **Unsafe**.

---

### Part B: Worked Example (Banker's Algorithm)

> [!example] Step-by-Step Safety Check
> Consider $5$ processes ($P_0 \dots P_4$) and $3$ resource types: **$A$ ($10$ instances), $B$ ($5$ instances), $C$ ($7$ instances)**.
>
> **Snapshot at $T_0$:**
>
> | Process | Allocation ($A, B, C$) | Max ($A, B, C$) | **Need** $= \text{Max} - \text{Alloc}$ |
> | :---: | :---: | :---: | :---: |
> | $P_0$ | $0, 1, 0$ | $7, 5, 3$ | **$7, 4, 3$** |
> | $P_1$ | $2, 0, 0$ | $3, 2, 2$ | **$1, 2, 2$** |
> | $P_2$ | $3, 0, 2$ | $9, 0, 2$ | **$6, 0, 0$** |
> | $P_3$ | $2, 1, 1$ | $2, 2, 2$ | **$0, 1, 1$** |
> | $P_4$ | $0, 0, 2$ | $4, 3, 3$ | **$4, 3, 1$** |
>
> * Total Allocated: $A = 7,\ B = 2,\ C = 5$.
> * **`Available`** $= (10-7,\ 5-2,\ 7-5) = \mathbf{(3, 3, 2)}$.
>
> **Running the Safety Algorithm (`Work` starts at $(3, 3, 2)$):**
> 1. Check $P_0$: Need $(7, 4, 3) \le (3, 3, 2)$? **No.**
> 2. Check $P_1$: Need $(1, 2, 2) \le (3, 3, 2)$? **Yes!** Run $P_1$.
>    * `Work` $= (3, 3, 2) + (2, 0, 0) = \mathbf{(5, 3, 2)}$.
> 3. Check $P_2$: Need $(6, 0, 0) \le (5, 3, 2)$? **No.**
> 4. Check $P_3$: Need $(0, 1, 1) \le (5, 3, 2)$? **Yes!** Run $P_3$.
>    * `Work` $= (5, 3, 2) + (2, 1, 1) = \mathbf{(7, 4, 3)}$.
> 5. Check $P_4$: Need $(4, 3, 1) \le (7, 4, 3)$? **Yes!** Run $P_4$.
>    * `Work` $= (7, 4, 3) + (0, 0, 2) = \mathbf{(7, 4, 5)}$.
> 6. Check $P_0$: Need $(7, 4, 3) \le (7, 4, 5)$? **Yes!** Run $P_0$.
>    * `Work` $= (7, 4, 5) + (0, 1, 0) = \mathbf{(7, 5, 5)}$.
> 7. Check $P_2$: Need $(6, 0, 0) \le (7, 5, 5)$? **Yes!** Run $P_2$.
>    * `Work` $= (7, 5, 5) + (3, 0, 2) = \mathbf{(10, 5, 7)}$ *(All resources reclaimed!)*.
>
> **Result:** System is in a **Safe State** with Safe Sequence: $\mathbf{\langle P_1, P_3, P_4, P_0, P_2 \rangle}$.

---

### Part C: The Resource-Request Algorithm
When process $P_i$ makes a live request $\text{Request}_i$:
1. **Check 1 (Exceeds Max?):** If $\text{Request}_i \le \text{Need}_i$, proceed; otherwise raise an **error** (process exceeded its declared maximum).
2. **Check 2 (Available?):** If $\text{Request}_i \le \text{Available}$, proceed; otherwise $P_i$ must **wait**.
3. **Pretend to Allocate:** Temporarily modify the state:
   * $\text{Available} = \text{Available} - \text{Request}_i$
   * $\text{Allocation}_i = \text{Allocation}_i + \text{Request}_i$
   * $\text{Need}_i = \text{Need}_i - \text{Request}_i$
4. **Run Safety Algorithm:**
   * If the new state is **Safe** $\implies$ **Grant** the request permanently.
   * If the new state is **Unsafe** $\implies$ **Roll back** the temporary changes and make $P_i$ **wait**.

> [!example] Live Request Check
> Using the snapshot above, suppose **$P_1$ requests $(1, 0, 2)$**:
> 1. $(1, 0, 2) \le \text{Need}_1(1, 2, 2)$? **Yes.**
> 2. $(1, 0, 2) \le \text{Available}(3, 3, 2)$? **Yes.**
> 3. Pretend state: `Available` $= (2, 3, 0)$, `Alloc_1` $= (3, 0, 2)$, `Need_1` $= (0, 2, 0)$.
> 4. Safety check still succeeds with $\langle P_1, P_3, P_4, P_0, P_2 \rangle$ $\implies$ **Request Granted!**

---

## 4. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **Which of the 4 Coffman conditions is most practically prevented in real-world software engineering?**
>    * *Answer:* **Circular Wait**, by imposing a strict global ordering on locks (every thread must always acquire `Lock_1` before `Lock_2`).
> 2. **If a system enters an Unsafe State, does that mean it is immediately deadlocked?**
>    * *Answer:* **No.** An unsafe state only means the OS *cannot guarantee* a deadlock won't occur if all processes request their maximum declared resources. Deadlock is a strict subset of Unsafe States.
> 3. **Why is Banker's Algorithm rarely used in general-purpose OSes like Linux or Windows?**
>    * *Answer:* Because it requires processes to know and declare their **maximum resource needs in advance** (which is almost impossible for dynamic apps), assumes a fixed number of processes and resources, and incurs $O(m \cdot n^2)$ overhead on every request.

---

**Next Chapter:** [[03 - Deadlock Detection & Recovery]]