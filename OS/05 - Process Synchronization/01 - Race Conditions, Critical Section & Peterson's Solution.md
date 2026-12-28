# Race Conditions, Critical Section & Peterson's Solution

> [!abstract] Chapter Overview
> When cooperating processes or threads access **shared data concurrently**, unpredictable interleaving can corrupt that data. This chapter introduces **Process Synchronization**, demonstrates how a **Race Condition** occurs at the machine-instruction level, defines the **Critical Section Problem** and its three strict requirements, and walks through **Peterson's Solution**.

---

## 1. Introduction to Process Synchronization

In a multiprogrammed or multi-core OS, processes and threads frequently share resources (memory, files, buffers, databases). **Process Synchronization** is the coordination of concurrent processes so that **shared data remains consistent** regardless of how the CPU scheduler interleaves their execution.

---

## 2. Race Conditions

A **Race Condition** occurs when two or more processes/threads access and manipulate the **same shared data concurrently**, and the final outcome depends on the **exact order (timing)** in which their instructions execute.

### Classic Example: `counter++` vs. `counter--`
Suppose `counter = 5` is a shared variable.
* **Producer** executes `counter++`
* **Consumer** executes `counter--`

Although `counter++` looks like a single line of C/Java code, the CPU compiles it into **three separate machine instructions**:
1. `register1 = counter` (Load)
2. `register1 = register1 + 1` (Increment)
3. `counter = register1` (Store)

Similarly, `counter--` compiles into:
1. `register2 = counter` (Load)
2. `register2 = register2 - 1` (Decrement)
3. `counter = register2` (Store)

#### Corrupted Interleaving Trace
Suppose the OS preempts the Producer right before it writes back to memory:

| Step | Process | Instruction Executed | Value |
| :---: | :--- | :--- | :--- |
| $T_0$ | Producer | `register1 = counter` | `register1 = 5` |
| $T_1$ | Producer | `register1 = register1 + 1` | `register1 = 6` |
| $T_2$ | Consumer | `register2 = counter` | `register2 = 5` |
| $T_3$ | Consumer | `register2 = register2 - 1` | `register2 = 4` |
| $T_4$ | Producer | `counter = register1` | `counter = 6` |
| $T_5$ | Consumer | `counter = register2` | **`counter = 4`** *(Wrong! Should be $5$)* |

> [!warning] Why This Happens
> Because the OS can context-switch between *any* two machine instructions, we got `counter = 4` (or `6` if $T_4$ and $T_5$ flipped) instead of the logically correct value **`5`**. To prevent this, only **one** process can be allowed to modify `counter` at a time.

---

## 3. The Critical Section Problem

Consider a system of $n$ processes $\{P_0, P_1, \dots, P_{n-1}\}$. Each process has a segment of code called a **Critical Section (CS)** in which it may be changing common variables, updating a table, writing a file, etc.

**The Core Rule:** When one process is executing in its **Critical Section**, **no other process** is allowed to execute in its Critical Section.

### General Structure of a Process

```mermaid
flowchart TB
    E[Entry Section<br/><i>Request permission to enter CS</i>] --> CS[Critical Section<br/><i>Access/modify shared data</i>]
    CS --> EX[Exit Section<br/><i>Release lock / notify others</i>]
    EX --> R[Remainder Section<br/><i>Normal non-shared code</i>]
    R -->|Loop| E

    style CS fill:#c53030,stroke:#742a2a,color:#ffffff
```

```c
do {
    // 1. Entry Section: acquire permission / lock
    
    // 2. Critical Section: access shared resources
    
    // 3. Exit Section: release permission / lock
    
    // 4. Remainder Section: independent code
} while (true);
```

---

## 4. Critical Section Requirements

Any valid solution to the Critical Section Problem **must satisfy all three** of the following requirements:

1. **Mutual Exclusion (Safety):**
   * If process $P_i$ is executing in its Critical Section, then **no other process** can be executing in its Critical Section at the same time.
2. **Progress (No Deadlock / Liveness):**
   * If **no process** is currently in its Critical Section and some processes wish to enter, then **only** those processes not executing in their Remainder Section can participate in deciding which enters next—and this selection **cannot be postponed indefinitely**.
   * *Plain English:* A process sitting in its Remainder Section must not block an interested process from entering the CS.
3. **Bounded Waiting (No Starvation / Fairness):**
   * There must exist a **bound (limit)** on the number of times other processes are allowed to enter their Critical Sections after a process has made a request to enter its Critical Section and before that request is granted.
   * *Plain English:* Every requesting process is guaranteed to get its turn eventually.

---

## 5. Peterson's Solution

**Peterson's Solution** is a classic **software-based** solution to the Critical Section Problem restricted to **two processes** ($P_i$ and $P_j$, where $j = 1 - i$).

### Shared Data Structures
The two processes share two variables:
* `int turn;` — Indicates **whose turn** it is to enter the Critical Section.
* `boolean flag[2];` — Indicates whether a process is **ready (wants)** to enter the Critical Section (`flag[i] = true` means $P_i$ wants to enter).

### Algorithm (For Process $P_i$)
```c
do {
    flag[i] = true;          // I want to enter CS
    turn = j;                // Politely give the turn to the other process (Pj)
    while (flag[j] && turn == j)
        ;                    // Busy wait if Pj wants to enter AND it's Pj's turn

    /* --- CRITICAL SECTION --- */

    flag[i] = false;         // Exit Section: I am done

    /* --- REMAINDER SECTION --- */
} while (true);
```

### Verification Against the 3 Requirements
1. **Mutual Exclusion is Preserved:**
   * $P_i$ enters CS only if `flag[j] == false` **or** `turn == i`.
   * If both $P_i$ and $P_j$ try to enter simultaneously, both `flag[0]` and `flag[1]` are `true`. However, `turn` can hold **only one value** ($0$ or $1$) at a time—whichever process wrote to `turn` *last* overwrites it and lets the *other* process enter first. Thus, both cannot enter simultaneously.
2. **Progress is Satisfied:**
   * If $P_j$ is not interested (`flag[j] == false`), $P_i$ immediately bypasses the `while` loop and enters CS.
   * If both are interested, `turn` strictly breaks the tie so one of them enters immediately.
3. **Bounded Waiting is Satisfied:**
   * Once $P_j$ exits its CS, it sets `flag[j] = false`, allowing $P_i$ to enter. Even if $P_j$ immediately loops around and tries to re-enter, it sets `turn = i`, guaranteeing $P_i$ enters **after at most 1 wait**.

> [!warning] Modern Hardware Caveat
> Peterson's Solution is **not guaranteed to work on modern multi-core CPUs** without **Memory Barriers**. Modern compilers and processors reorder independent read/write instructions (`flag[i] = true` and `turn = j`) for performance, which can break mutual exclusion unless explicit hardware memory fences are inserted.

---

## 6. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **Why is a simple high-level statement like `counter++` vulnerable to a Race Condition?**
>    * *Answer:* Because it is **not atomic**—the CPU executes it as three separate instructions (Load, Increment, Store). A context switch between any of those steps lets another process read a stale value and overwrite the update.
> 2. **In Peterson's Solution, why does process $P_i$ set `turn = j` (the other process) instead of `turn = i`?**
>    * *Answer:* Setting `turn = j` is a tie-breaker of politeness. If both processes arrive at the exact same time, whichever one executes `turn = ...` *second* gives priority to the one that arrived *first*, preventing both from entering simultaneously or deadlocking.
> 3. **What is the difference between Progress and Bounded Waiting?**
>    * *Answer:* **Progress** ensures the system as a whole doesn't stall when the CS is free (no deadlock). **Bounded Waiting** ensures no individual process is bypassed forever by other processes (no starvation).

---

**Next Chapter:** [[02 - Hardware Synchronization, Mutex Locks & Semaphores]]