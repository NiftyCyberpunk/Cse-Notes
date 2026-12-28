# Hardware Synchronization, Mutex Locks & Semaphores

> [!abstract] Chapter Overview
> Software-only solutions like Peterson's Solution are difficult to scale beyond two processes and can break on modern multi-core CPUs. Operating systems instead rely on **atomic hardware instructions** to build clean, high-level synchronization primitives—most notably **Mutex Locks** and **Semaphores**.

**Previous Chapter:** [[01 - Race Conditions, Critical Section & Peterson's Solution]]

---

## 1. Hardware Synchronization

Modern CPUs provide special **atomic (uninterruptible) hardware instructions** that execute as a single, indivisible unit. Even on a multi-core processor, if two cores execute an atomic instruction simultaneously, the hardware guarantees they execute sequentially in some arbitrary order.

### 1.1 `test_and_set()` Instruction
Atomically **reads** the current value of a boolean memory location and **sets** it to `true` in a single indivisible step.

```c
// Hardware-level atomic definition
boolean test_and_set(boolean *target) {
    boolean rv = *target;
    *target = true;
    return rv;
}
```

**Using `test_and_set()` for Mutual Exclusion:**
```c
// Shared variable initialized to false
boolean lock = false;

do {
    while (test_and_set(&lock))
        ; // Busy wait until lock becomes false

    /* --- CRITICAL SECTION --- */

    lock = false; // Release lock

    /* --- REMAINDER SECTION --- */
} while (true);
```
* **Pros:** Simple, works for any number of processes and multi-core CPUs.
* **Cons:** Satisfies Mutual Exclusion and Progress, but **does not guarantee Bounded Waiting** (a waiting process could starve).

### 1.2 `compare_and_swap()` (CAS) Instruction
Atomically compares the value at a memory location (`*value`) with an `expected` value; **only if they match**, it updates `*value` to `new_value`. It always returns the original value.

```c
// Hardware-level atomic definition
int compare_and_swap(int *value, int expected, int new_value) {
    int temp = *value;
    if (*value == expected)
        *value = new_value;
    return temp;
}
```

**Using CAS for Mutual Exclusion:**
```c
// Shared variable initialized to 0
int lock = 0;

do {
    while (compare_and_swap(&lock, 0, 1) != 0)
        ; // Busy wait

    /* --- CRITICAL SECTION --- */

    lock = 0; // Release lock

    /* --- REMAINDER SECTION --- */
} while (true);
```

### 1.3 Atomic Variables & Memory Barriers
* **Atomic Variables:** Built on top of CAS (e.g., `std::atomic<int>` in C++, `AtomicInteger` in Java). They provide lock-free atomic operations like `increment()` for simple counters without needing a full mutex.
* **Memory Barriers (Memory Fences):** Hardware instructions that force all memory loads and stores *before* the barrier to complete before any loads/stores *after* the barrier begin—preventing CPU instruction reordering from breaking synchronization.

---

## 2. Mutex Locks

Hardware instructions are too low-level for application programmers to use directly. The simplest OS-level synchronization tool is the **Mutex Lock** (short for **Mutual Exclusion**).

A process must **`acquire()`** the lock before entering a critical section and **`release()`** the lock when exiting it.

```c
acquire() {
    while (!available)
        ; // Busy wait (Spinlock)
    available = false;
}

release() {
    available = true;
}
```
*(Both `acquire()` and `release()` are implemented atomically using hardware instructions like CAS).*

### Busy Waiting & Spinlocks
* The basic mutex above requires **Busy Waiting**: while one process is in its critical section, any other process trying to call `acquire()` loops continuously in a `while` loop, burning CPU cycles without doing useful work.
* A lock that uses busy waiting is called a **Spinlock** (because the process "spins" while waiting for the lock).

> [!tip] When Is a Spinlock Actually Good?
> On a **single-core CPU**, busy waiting is purely wasteful. However, on a **multi-core CPU**, if a lock is expected to be held for a **very short time** (shorter than two context switches), a **Spinlock** is *faster* than putting the thread to sleep and waking it up later.

---

## 3. Semaphores

A **Semaphore ($S$)** is a more powerful synchronization tool introduced by Edsger Dijkstra. It is an **integer variable** that, apart from initialization, is accessed **only** through two standard **atomic** operations: **`wait()`** (historically called $P$, from Dutch *proberen* — "to test") and **`signal()`** (historically called $V$, from *verhogen* — "to increment").

### Basic (Busy-Wait) Definition
```c
wait(S) {
    while (S <= 0)
        ; // Busy wait
    S--;
}

signal(S) {
    S++;
}
```

### Block-and-Wakeup Implementation (No Busy Waiting)
To eliminate busy waiting, each semaphore has an associated **waiting queue** of PCBs:
* **`wait(S)`:** Decrements `S`. If `S < 0`, the process **blocks itself** (`sleep()`) and is placed into the semaphore's waiting queue (the CPU switches to another ready process).
* **`signal(S)`:** Increments `S`. If `S <= 0`, a waiting process is removed from the semaphore's queue and **woken up** (`wakeup()`), moving it back to the Ready Queue.

```mermaid
flowchart LR
    P[Process calls wait(S)] --> D[S = S - 1]
    D --> C{Is S < 0?}
    C -->|No| CS[Enter Critical Section]
    C -->|Yes| B[Block Process<br/>Add to Semaphore Queue]
    SIG[Another Process calls signal(S)] --> INC[S = S + 1]
    INC --> W{Is S <= 0?}
    W -->|Yes| R[Remove from Queue<br/>Move to Ready Queue]
```

> [!info] Meaning of a Negative Semaphore Value
> In the block-and-wakeup implementation, if $S < 0$, its **magnitude ($|S|$)** equals the exact **number of processes currently waiting** on that semaphore!

---

## 4. Binary Semaphore vs. Counting Semaphore

| Feature | Binary Semaphore | Counting Semaphore |
| :--- | :--- | :--- |
| **Value Range** | Strictly **$0$ or $1$** | Unrestricted **integer domain** ($0, 1, 2, \dots, N$) |
| **Primary Purpose** | **Mutual Exclusion** (acts like a lock) or signaling between 2 tasks | Controlling access to a **pool of $N$ identical resources** (e.g., $5$ database connections) |
| **Initial Value** | Usually `1` (for mutual exclusion) or `0` (for signaling) | Initialized to $N$ (total number of available resource instances) |

### Mutex vs. Binary Semaphore (Common Exam Question!)
Although both can restrict access to 1 process at a time, they are **not** the same:
* **Ownership:** A **Mutex** has strict **ownership**—*only* the thread that locked (`acquire()`) the mutex can unlock (`release()`) it.
* **No Ownership:** A **Binary Semaphore** has **no ownership**—Thread A can call `wait()` and a completely different Thread B can call `signal()`. This makes semaphores ideal for **signaling/ordering** (e.g., ensuring Task 1 finishes before Task 2 starts), whereas Mutexes are strictly for **locking**.

---

## 5. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **Why can't `wait(S)` and `signal(S)` be implemented as normal, non-atomic C functions?**
>    * *Answer:* If two processes execute `wait(S)` simultaneously when `S = 1`, a context switch between checking `S <= 0` and executing `S--` would allow **both** processes to enter the Critical Section, causing a race condition on the semaphore itself.
> 2. **If a Counting Semaphore is initialized to $10$, and $15$ `wait()` operations and $3$ `signal()` operations are performed on it, what is its final value?**
>    * *Answer:* $10 - 15 + 3 = \mathbf{-2}$. (This means $2$ processes are currently blocked in the semaphore's waiting queue).
> 3. **What is the key conceptual difference between a Mutex and a Binary Semaphore?**
>    * *Answer:* **Ownership.** A Mutex is a locking mechanism owned by the thread that acquired it (only that thread can release it). A Binary Semaphore is a signaling mechanism with no ownership—any thread can `signal()` it.

---

**Next Chapter:** [[03 - Classical Synchronization Problems]]