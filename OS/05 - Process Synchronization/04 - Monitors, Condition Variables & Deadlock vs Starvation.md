# Monitors, Condition Variables & Deadlock vs Starvation

> [!abstract] Chapter Overview
> While **Semaphores** are powerful, using them correctly is notoriously error-prone—a single misplaced `wait()` or forgotten `signal()` can silently cause deadlocks or data corruption. This chapter introduces **Monitors** and **Condition Variables** as safer, high-level synchronization constructs, and closes the unit by contrasting **Deadlock** and **Starvation** (setting the stage for Unit 6).

**Previous Chapter:** [[03 - Classical Synchronization Problems]]

---

## 1. Monitors

A **Monitor** is a high-level programming language synchronization construct (an **Abstract Data Type**) that encapsulates **shared data** and the **procedures (functions)** that operate on that data into a single module.

### Core Property: Implicit Mutual Exclusion
* **Only ONE process/thread can be active inside a monitor at any given time.**
* The compiler/runtime automatically enforces mutual exclusion—programmers **do not** have to manually write `wait(mutex)` or `signal(mutex)`.
* If Process B calls a monitor procedure while Process A is already inside, Process B is automatically placed in the monitor's **Entry Queue** until Process A exits.

```mermaid
flowchart TB
    EQ[Entry Queue<br/><i>Processes waiting to enter monitor</i>] --> MON

    subgraph MON [Monitor - Only 1 Active Process Allowed]
        direction TB
        SD[Private Shared Data]
        OP[Monitor Procedures / Functions]
        CQ1[Condition Queue x]
        CQ2[Condition Queue y]
    end
```

### Basic Monitor Syntax (Pseudocode)
```c
monitor MonitorName {
    // Shared variable declarations (private to monitor)

    procedure P1(...) { ... }
    procedure P2(...) { ... }

    initialization_code(...) { ... }
}
```
* **Real-World Implementations:** Java's `synchronized` methods/blocks, C#'s `lock`, and Python's `threading.Condition`.

---

## 2. Condition Variables

A monitor guarantees mutual exclusion, but sometimes a process inside a monitor **cannot proceed** until a specific condition becomes true (e.g., a Consumer inside a monitor discovers the buffer is empty). If it simply loops, it holds the monitor lock forever and deadlocks the Producer!

To solve this, monitors provide **Condition Variables** (e.g., `condition x, y;`), which support only **two operations**:

1. **`x.wait()`:**
   * The calling process **suspends itself** and is placed into Condition Queue `x`.
   * **Crucially**, it **automatically releases the monitor lock**, allowing another process (e.g., a Producer) to enter the monitor.
2. **`x.signal()`:**
   * Resumes **exactly one** suspended process from Condition Queue `x`.
   * **Key Difference from Semaphores:** If **no** process is currently waiting on `x`, **`x.signal()` has NO effect** (it is lost and does not increment any counter). In contrast, a semaphore's `signal()` always increments its integer value.

### Signal Semantics: Hoare vs. Mesa
When Process $P$ calls `x.signal()` and wakes up Process $Q$, **both** $P$ and $Q$ are now ready inside the monitor—which violates mutual exclusion! Two standard rules resolve this:

| Semantics | Behavior When $P$ Calls `x.signal()` | Practical Usage |
| :--- | :--- | :--- |
| **Signal-and-Wait (Hoare)** | $P$ immediately **blocks/waits** until $Q$ leaves the monitor (or waits on another condition). | Mostly theoretical; guarantees the condition is still true when $Q$ runs. |
| **Signal-and-Continue (Mesa)** | $P$ **continues executing** until it exits the monitor; $Q$ moves to the Entry Queue and waits for $P$ to finish. | **Used in practice** (Java, POSIX `pthread_cond`, C#). *Requires re-checking the condition in a `while` loop!* |

> [!tip] Why You Always Use `while` (Not `if`) with Condition Variables
> Under **Signal-and-Continue (Mesa)** semantics, by the time the woken thread $Q$ actually re-acquires the monitor lock, another thread might have snuck in and changed the condition back to false. Therefore, always write:
> ```c
> while (buffer_is_empty)
>     not_empty.wait();
> ```

---

## 3. Deadlock vs. Starvation

Incorrect use of synchronization primitives (locks, semaphores, or monitors) can lead to two major liveness failures: **Deadlock** and **Starvation**.

### Deadlock
A situation where **two or more processes are waiting indefinitely** for an event (typically a resource release or `signal()`) that can **only be caused by one of the other waiting processes**.
* *Example:* Process $P_0$ holds Lock $A$ and waits for Lock $B$; Process $P_1$ holds Lock $B$ and waits for Lock $A$. Neither can ever proceed.

### Starvation (Indefinite Blocking)
A situation where a process is **ready to run**, and the system as a whole is making progress, **but that specific process is perpetually denied access** to the CPU or a synchronization lock (e.g., due to an unfair LIFO waiting queue or strict priority scheduling without aging).

### Comparison Table: Deadlock vs. Starvation

| Feature | Deadlock | Starvation |
| :--- | :--- | :--- |
| **Core Cause** | **Circular wait** for mutually held resources. | **Unfair scheduling** or resource allocation policy. |
| **System Progress** | **Zero** — All involved processes are permanently stuck. | **Partial** — High-priority/other processes continue making progress. |
| **Can It Resolve Naturally?** | **No** (requires OS intervention/killing a process). | **Yes** (if high-priority load eventually drops, or via **Aging**). |
| **Relationship** | Every deadlock involves starvation of the deadlocked processes. | Starvation does **not** necessarily mean a deadlock exists. |

> [!info] Two Bonus Failure Modes to Know
> * **Livelock:** Processes are *not* blocked—they keep actively changing state in response to each other, yet make **zero forward progress** (like two polite people stepping left and right in a hallway to let each other pass).
> * **Priority Inversion:** A **high-priority** process is forced to wait because a **low-priority** process holds a lock it needs—and a **medium-priority** process preempts the low-priority process. **Solution:** **Priority Inheritance Protocol** (temporarily boost the low-priority lock-holder to the high-priority process's level until it releases the lock).

---

## 4. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **How does `x.signal()` on a Monitor Condition Variable differ from `signal(S)` on a Semaphore?**
>    * *Answer:* A Semaphore's `signal(S)` **always** increments the semaphore's state (remembering the signal for future `wait()` calls). A Condition Variable's `x.signal()` has **no memory**—if no process is currently waiting in queue `x`, the signal does nothing and is lost.
> 2. **Why must you wrap `wait()` inside a `while` loop instead of an `if` statement in Java/POSIX condition variables?**
>    * *Answer:* Because modern languages use **Signal-and-Continue (Mesa)** semantics (and can also experience spurious wakeups). Between the time a thread is signaled and the time it re-acquires the lock, another thread may have invalidated the condition, so it must be re-checked.
> 3. **What is Priority Inversion, and how does Priority Inheritance solve it?**
>    * *Answer:* Priority Inversion happens when a high-priority task waits on a lock held by a low-priority task that gets preempted by medium-priority tasks. **Priority Inheritance** temporarily raises the low-priority task's priority to match the waiting high-priority task so it finishes quickly and releases the lock.

---
