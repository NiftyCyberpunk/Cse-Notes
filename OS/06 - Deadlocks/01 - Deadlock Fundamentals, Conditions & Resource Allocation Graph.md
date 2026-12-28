# Deadlock Fundamentals, Conditions & Resource Allocation Graph

> [!abstract] Chapter Overview
> A **Deadlock** occurs when a set of blocked processes are each holding a resource and waiting to acquire a resource held by another process in the set. Because none of them can proceed, they remain stuck forever. This chapter covers the **System Resource Model**, the **4 Necessary (Coffman) Conditions**, **Resource Allocation Graphs (RAG)**, and the **4 high-level Deadlock Handling Strategies**.

---

## 1. Introduction to Deadlocks & System Model

In a multiprogrammed OS, processes compete for a finite number of system **resources** (e.g., CPU cycles, RAM, files, mutex locks, printers). Each resource type $R_i$ may have $W_i$ identical **instances** (e.g., a system with $4$ CPU cores has $4$ instances of resource type `CPU`).

Under normal operation, a process must utilize a resource in the following **3-step sequence**:
1. **Request:** The process requests the resource (via a system call like `open()` or `acquire()`). If it cannot be granted immediately, the process must wait.
2. **Use:** The process operates on the resource (e.g., writes to the file, holds the lock).
3. **Release:** The process releases the resource (`close()`, `release()`).

> [!info] Formal Definition of Deadlock
> A set of processes is in a **deadlocked state** when **every process in the set is waiting for an event that can be caused only by another process in the set**.

---

## 2. Necessary Conditions for Deadlock (Coffman Conditions)

A deadlock situation can arise **if and only if all four** of the following conditions hold **simultaneously** in a system:

1. **Mutual Exclusion:**
   * At least one resource must be held in a **non-shareable mode**—only one process at a time can use the resource. If another process requests it, the requesting process must wait until the resource is released.
2. **Hold and Wait:**
   * A process must be **holding at least one resource** and simultaneously **waiting to acquire additional resources** that are currently being held by other processes.
3. **No Preemption:**
   * Resources **cannot be forcibly taken away (preempted)** from a process. A resource can be released only **voluntarily** by the process holding it, after that process has completed its task.
4. **Circular Wait:**
   * A closed chain of waiting processes $\{P_0, P_1, \dots, P_n\}$ must exist such that $P_0$ is waiting for a resource held by $P_1$, $P_1$ is waiting for a resource held by $P_2$, $\dots$, and $P_n$ is waiting for a resource held by $P_0$.

> [!tip] Key Takeaway
> Breaking **even one** of these four conditions is mathematically guaranteed to make a deadlock impossible! (This is the exact basis of [[02 - Deadlock Prevention & Avoidance (Banker's Algorithm)|Deadlock Prevention]]).

---

## 3. Resource Allocation Graph (RAG)

Deadlocks can be described precisely using a directed graph called a **System Resource Allocation Graph (RAG)**, denoted as $G = (V, E)$.

### Graph Components
* **Vertices ($V$):** Partitioned into two sets:
  * **Processes ($P = \{P_1, P_2, \dots, P_n\}$):** Represented as **circles**.
  * **Resource Types ($R = \{R_1, R_2, \dots, R_m\}$):** Represented as **rectangles**, with dots inside indicating the number of available instances.
* **Directed Edges ($E$):**
  * **Request Edge ($P_i \to R_j$):** Process $P_i$ has requested an instance of resource $R_j$ and is currently waiting for it.
  * **Assignment Edge ($R_j \to P_i$):** An instance of resource $R_j$ has been allocated (assigned) to process $P_i$.

### Example: RAG with a Deadlock Cycle

```mermaid
flowchart LR
    P1((P1)) -->|Request| R2[R2 - 1 instance]
    R2 -->|Assigned| P2((P2))
    P2 -->|Request| R1[R1 - 1 instance]
    R1 -->|Assigned| P1
```

In the graph above, $P_1 \to R_2 \to P_2 \to R_1 \to P_1$ forms a **cycle**. Since $R_1$ and $R_2$ each have only $1$ instance, **both $P_1$ and $P_2$ are deadlocked**.

### The 3 Golden Cycle Rules for RAGs

| Graph Condition | Single-Instance Resources | Multi-Instance Resources |
| :--- | :--- | :--- |
| **No Cycle Exists** | **No Deadlock** | **No Deadlock** |
| **Cycle Exists** | **Deadlock Guaranteed** *(Necessary & Sufficient)* | **Deadlock Possible** *(Necessary, NOT Sufficient)* |

> [!warning] Why a Cycle Doesn't Always Mean Deadlock (Multi-Instance)
> If a resource type in the cycle has **multiple instances** (say $2$ instances), an external process *outside* the cycle might hold the second instance. When that external process finishes and releases its instance, one of the processes in the cycle can acquire it, finish its work, and **break the cycle**!

---

## 4. Deadlock Handling Strategies (Overview)

Generally, operating systems handle the deadlock problem in one of **four ways**:

1. **Deadlock Prevention:**
   * Design the system to ensure that **at least one of the 4 Coffman conditions can never hold** (strict rules on how resources are requested).
2. **Deadlock Avoidance:**
   * Require processes to declare their **maximum future resource needs** in advance. Before granting any request, the OS checks whether the allocation keeps the system in a **Safe State** (e.g., **Banker's Algorithm**).
3. **Deadlock Detection & Recovery:**
   * Allow the system to enter a deadlocked state, periodically run an algorithm to **detect** it, and then **recover** from it (by killing processes or preempting resources).
4. **Deadlock Ignorance (The Ostrich Algorithm):**
   * **Ignore the problem altogether** and pretend deadlocks never occur in the system.
   * *Why?* Deadlocks are relatively rare in general-purpose desktop systems, whereas Prevention/Avoidance/Detection impose heavy runtime performance overhead and restrict programmers.
   * *Used by:* **Windows, Linux, and macOS** (it is left to application developers to handle deadlocks, or the user simply kills the frozen app / reboots).

---

## 5. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **If a system has a cycle in its Resource Allocation Graph, is it *always* in a deadlock?**
>    * *Answer:* **No.** A cycle guarantees deadlock **only if** every resource type involved in the cycle has a **single instance**. If resources have multiple instances, a cycle is a necessary condition for deadlock, not a sufficient one.
> 2. **Which Coffman condition implies the other three? (Trick question!)**
>    * *Answer:* **Circular Wait** actually implies **Hold and Wait** (a process in a circular wait must be holding one resource while waiting for another). However, all four are still listed as the standard necessary conditions.
> 3. **Why do major OSes like Linux and Windows use the Ostrich Algorithm (ignoring deadlocks)?**
>    * *Answer:* It is a **cost-vs-benefit trade-off**. Enforcing strict deadlock prevention or running Banker's Algorithm on every resource request degrades performance and usability far more than the occasional frozen application.

---

**Next Chapter:** [[02 - Deadlock Prevention & Avoidance (Banker's Algorithm)]]