# Deadlock Detection & Recovery

> [!abstract] Chapter Overview
> If an operating system chooses neither to **prevent** nor to **avoid** deadlocks, a deadlock state may occur. In this approach, the OS provides two mechanisms: a **Detection Algorithm** to examine the state of the system and determine whether a deadlock has occurred, and a **Recovery Scheme** to break the deadlock and restore normal operation.

**Previous Chapter:** [[02 - Deadlock Prevention & Avoidance (Banker's Algorithm)]]

---

## 1. Deadlock Detection

Just like Deadlock Avoidance, the detection algorithm depends on whether each resource type has a **single instance** or **multiple instances**.

### 1.1 Single-Instance Resources: Wait-For Graph (WFG)
When all resources have only **one instance**, we can simplify the Resource Allocation Graph (RAG) into a **Wait-For Graph** by removing all resource nodes and collapsing the edges:
* If $P_i \to R_q$ and $R_q \to P_j$ exist in the RAG, we draw a direct edge **$P_i \to P_j$** in the Wait-For Graph (meaning "$P_i$ is waiting for $P_j$ to release a resource").

```mermaid
flowchart LR
    subgraph RAG [Resource Allocation Graph]
        direction LR
        P1A((P1)) --> R2[R2] --> P2A((P2))
        P2A --> R1[R1] --> P1A
    end

    subgraph WFG [Equivalent Wait-For Graph]
        direction LR
        P1B((P1)) -->|waits for| P2B((P2))
        P2B -->|waits for| P1B
    end
```

* **Detection Rule:** A deadlock exists in the system **if and only if** the Wait-For Graph contains a **cycle**.
* **Time Complexity:** Detecting a cycle in a graph with $n$ processes takes $O(n^2)$ operations.

### 1.2 Multi-Instance Resources: Detection Algorithm
When resource types have **multiple instances**, a Wait-For Graph is insufficient. Instead, we use an algorithm very similar to Banker's Safety Algorithm, but using **current `Request` matrices** instead of future `Max`/`Need` matrices:

* **`Available[m]`:** Number of currently available instances of each resource type.
* **`Allocation[n][m]`:** Number of resources of each type currently allocated to each process.
* **`Request[n][m]`:** Current active resource request of each process.

**Algorithm Steps (Time Complexity: $O(m \cdot n^2)$):**
1. Initialize `Work = Available`. For each process $i = 0, \dots, n-1$:
   * If `Allocation[i] != 0`, set `Finish[i] = false`.
   * Otherwise (`Allocation[i] == 0`), set `Finish[i] = true` *(a process holding nothing cannot be part of a deadlock)*.
2. Find an index $i$ such that:
   * `Finish[i] == false`, **AND**
   * `Request[i] <= Work`
   *(If no such $i$ exists, jump to Step 4).*
3. Optimistically assume $P_i$ finishes and releases its resources:
   * `Work = Work + Allocation[i]`
   * `Finish[i] = true`
   * Go back to Step 2.
4. If `Finish[i] == false` for **any** process $i$, then the system is in a **Deadlocked State**—and specifically, every process $P_i$ with `Finish[i] == false` is **deadlocked**.

### 1.3 When Should the Detection Algorithm Be Invoked?
Running an $O(m \cdot n^2)$ algorithm on every single resource request is too expensive. The OS must balance **overhead** against **how quickly deadlocks are caught**:
* **Option A (Every Failed Request):** Run whenever a resource request cannot be granted immediately. *(Catches the exact process that caused the deadlock, but high CPU overhead).*
* **Option B (Periodic / Threshold-Based):** Run at fixed time intervals (e.g., once per hour) or whenever **CPU utilization drops below a threshold** (e.g., $< 40\%$), which often signals that many processes are stuck waiting.

---

## 2. Deadlock Recovery

Once a deadlock is detected, the system must break the cycle—either by notifying a human operator or automatically using one of **two OS recovery methods**:

### Method 1: Process Termination
Break the deadlock by aborting one or more deadlocked processes (reclaiming all resources allocated to them):
1. **Abort ALL Deadlocked Processes:**
   * *Pros:* Guaranteed to break the deadlock immediately.
   * *Cons:* **Very expensive**—processes that may have computed for hours lose all their work and must restart from scratch.
2. **Abort ONE Process at a Time (until the deadlock cycle is eliminated):**
   * *Pros:* Minimizes wasted work.
   * *Cons:* High overhead, because the **detection algorithm must be re-run** after each termination to check if the deadlock is broken.

**How to Choose Which Process to Abort (Victim Selection Factors):**
* Priority of the process (kill low-priority first).
* How long the process has already computed, and how much longer it needs to finish.
* How many and what type of resources the process is holding.
* How many more resources the process needs to complete.
* Whether the process is **interactive** (visible to user) or **batch** (background).

### Method 2: Resource Preemption
Instead of killing a process, **forcibly take (preempt)** resources away from one or more processes and give them to other processes until the deadlock cycle is broken.

Three critical issues must be addressed:
1. **Selecting a Victim:** Choose which resources and which process to preempt to **minimize cost** (e.g., fewest resources held, least CPU time consumed so far).
2. **Rollback:** Because a preempted process cannot continue normally without its resource, it must be **rolled back** to a safe prior state and restarted from there.
   * *Total Rollback:* Abort and restart the process from the very beginning (simplest).
   * *Checkpoint Rollback:* Roll back only as far as necessary to break the deadlock (requires the OS to save periodic checkpoints).
3. **Starvation:** If victim selection is based strictly on a fixed cost metric (like lowest priority), the **same process might be picked as the victim over and over again**.
   * *Solution:* Include the **number of rollbacks** in the cost factor so a process can only be chosen as a victim a finite number of times.

---

## 3. Master Comparison: All 4 Deadlock Handling Strategies

| Strategy | Core Mechanism | Runtime Overhead | Resource Utilization | Requires Advance Info? | Real-World Usage |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Prevention** | Break $\ge 1$ Coffman condition (e.g., lock ordering) | Low | **Low** (restrictive) | No | Lock ordering in kernels & databases |
| **Avoidance** | Check for **Safe State** (Banker's Algorithm) | **High** ($O(m \cdot n^2)$) | Moderate | **Yes** (`Max` matrix) | Mostly theoretical / specialized real-time systems |
| **Detection & Recovery** | Let deadlock happen, detect cycle, kill/preempt | Moderate (periodic) | **High** | No | **Databases (DBMS)** (transaction deadlock rollback) |
| **Ignorance (Ostrich)** | Pretend deadlocks never happen | **Zero** | **Highest** | No | **Windows, Linux, macOS** |

---

## 4. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **What is the key difference between Banker's Safety Algorithm and the Multi-Instance Deadlock Detection Algorithm?**
>    * *Answer:* Banker's Algorithm is proactive and uses the **`Need`** matrix (declared future *maximum* requests) to avoid unsafe states. The Detection Algorithm is reactive and uses the **`Request`** matrix (actual *current* pending requests) to see if processes are stuck right now.
> 2. **How do you prevent Starvation when using Resource Preemption for Deadlock Recovery?**
>    * *Answer:* By including the **number of times a process has already been rolled back** as part of the victim-selection cost function, ensuring no single process is repeatedly chosen as the victim.
> 3. **Why do Database Management Systems (DBMS) commonly use Deadlock Detection & Recovery instead of Ignorance?**
>    * *Answer:* Databases already maintain **transaction logs and rollback mechanisms** for crash recovery, making it easy and safe to detect a lock cycle, abort one transaction, roll it back cleanly, and automatically retry it.

---
