# Classical Synchronization Problems

> [!abstract] Chapter Overview
> Operating systems researchers use three classic concurrency puzzles to test and benchmark synchronization primitives (like semaphores and mutexes). This chapter walks through the **Producer–Consumer (Bounded-Buffer)**, **Readers–Writers**, and **Dining Philosophers** problems, along with their standard semaphore solutions and common deadlock pitfalls.

**Previous Chapter:** [[02 - Hardware Synchronization, Mutex Locks & Semaphores]]

---

## 1. The Producer–Consumer (Bounded-Buffer) Problem

### Problem Statement
* A **Producer** generates data items and places them into a shared fixed-size buffer of **$N$ slots**.
* A **Consumer** removes items from the buffer and processes them.
* **Constraints:**
  1. **Mutual Exclusion:** Only one process (producer or consumer) can modify the buffer at a time.
  2. **Buffer Full:** Producer must wait if all $N$ slots are full.
  3. **Buffer Empty:** Consumer must wait if the buffer is empty ($0$ items).

```mermaid
flowchart LR
    P[Producer] -->|wait(empty) → wait(mutex)| BUF[Bounded Buffer<br/>Size = N]
    BUF -->|signal(mutex) → signal(full)| C[Consumer]
```

### Semaphore Solution
We use **three semaphores**:
* `semaphore mutex = 1;` — Binary semaphore for mutual exclusion on the buffer.
* `semaphore empty = N;` — Counting semaphore tracking the number of **empty** slots (initially $N$).
* `semaphore full = 0;` — Counting semaphore tracking the number of **filled** slots (initially $0$).

```c
// --- PRODUCER PROCESS ---
do {
    // produce an item in next_produced

    wait(empty);        // Wait if no empty slots (empty--)
    wait(mutex);        // Lock the buffer

    /* --- CRITICAL SECTION: add next_produced to buffer --- */

    signal(mutex);      // Unlock the buffer
    signal(full);       // Increment count of full slots (full++)
} while (true);
```

```c
// --- CONSUMER PROCESS ---
do {
    wait(full);         // Wait if no full slots (full--)
    wait(mutex);        // Lock the buffer

    /* --- CRITICAL SECTION: remove an item from buffer --- */

    signal(mutex);      // Unlock the buffer
    signal(empty);      // Increment count of empty slots (empty++)

    // consume the item
} while (true);
```

> [!warning] Classic Exam Trap: Swapping `wait()` Order!
> What happens if the Producer swaps `wait(empty)` and `wait(mutex)` (calling `wait(mutex)` *first*)?
> * **Result: DEADLOCK!** If the buffer is full (`empty = 0`), the Producer acquires `mutex`, then blocks forever on `wait(empty)`. The Consumer now cannot acquire `mutex` to remove an item and call `signal(empty)`.
> * **Rule:** Always acquire the resource-counting semaphore (`empty`/`full`) **before** acquiring `mutex`. (The order of `signal()` calls does not cause deadlock, though releasing `mutex` first is better for performance).

---

## 2. The Readers–Writers Problem

### Problem Statement
A shared database or file is accessed by two types of concurrent processes:
* **Readers:** Only **read** the data (do not modify it).
* **Writers:** Can both **read and write** (modify) the data.

**Rules:**
1. **Multiple Readers** can read the shared data **simultaneously** without any conflict.
2. **Only ONE Writer** can access the shared data at a time—and **no Readers** (or other Writers) are allowed while a Writer is writing.

### Two Classic Variations
1. **First Readers–Writers Problem (Reader Priority):** No reader is kept waiting unless a writer already holds the lock. *(Risk: **Writer Starvation** if a continuous stream of readers arrives).*
2. **Second Readers–Writers Problem (Writer Priority):** Once a writer is ready, it performs its write as soon as possible—no new readers may start reading. *(Risk: **Reader Starvation**).*

### Semaphore Solution (First Readers–Writers Problem)
Shared data structures:
* `semaphore rw_mutex = 1;` — Common lock shared by both readers and writers (ensures mutual exclusion for writers).
* `semaphore mutex = 1;` — Protects updates to the `read_count` variable.
* `int read_count = 0;` — Tracks how many readers are currently reading.

```c
// --- WRITER PROCESS ---
do {
    wait(rw_mutex);     // Request exclusive access to the database

    /* --- CRITICAL SECTION: writing is performed --- */

    signal(rw_mutex);   // Release exclusive access
} while (true);
```

```c
// --- READER PROCESS ---
do {
    wait(mutex);        // Lock read_count
    read_count++;
    if (read_count == 1)
        wait(rw_mutex); // First reader locks out writers
    signal(mutex);      // Unlock read_count

    /* --- CRITICAL SECTION: reading is performed (multiple readers allowed!) --- */

    wait(mutex);        // Lock read_count
    read_count--;
    if (read_count == 0)
        signal(rw_mutex); // Last reader unlocks for waiting writers
    signal(mutex);      // Unlock read_count
} while (true);
```

---

## 3. The Dining Philosophers Problem

### Problem Statement
Five philosophers sit around a circular table with a bowl of rice in the center and **5 single chopsticks** placed between them (one between each pair of adjacent philosophers).
* A philosopher alternates between **Thinking** and **Eating**.
* To eat, a philosopher must pick up **both** their **left** chopstick (`i`) and **right** chopstick (`(i + 1) % 5`).
* A philosopher can only pick up one chopstick at a time and cannot grab a chopstick already held by a neighbor.

```mermaid
flowchart LR
    P0((P0)) --- C0[Chopstick 0] --- P1((P1))
    P1 --- C1[Chopstick 1] --- P2((P2))
    P2 --- C2[Chopstick 2] --- P3((P3))
    P3 --- C3[Chopstick 3] --- P4((P4))
    P4 --- C4[Chopstick 4] --- P0
```

### Naive Semaphore Solution (Leads to Deadlock!)
Represent each chopstick as a binary semaphore: `semaphore chopstick[5] = {1, 1, 1, 1, 1};`

```c
// Philosopher i (NAIVE - DEADLOCKS!)
do {
    wait(chopstick[i]);             // Pick up left chopstick
    wait(chopstick[(i + 1) % 5]);   // Pick up right chopstick

    /* --- EAT --- */

    signal(chopstick[i]);           // Put down left
    signal(chopstick[(i + 1) % 5]); // Put down right

    /* --- THINK --- */
} while (true);
```

> [!warning] Why This Deadlocks
> If all 5 philosophers become hungry at the **exact same instant** and each picks up their **left** chopstick (`chopstick[i]`), all 5 chopsticks are now `0`. When every philosopher tries to pick up their **right** chopstick, all 5 block forever—a classic **Circular Wait Deadlock**.

### 3 Standard Deadlock-Free Solutions
1. **Limit Concurrent Diners ($N - 1$ Rule):** Allow at most **4 philosophers** to sit at the table simultaneously (using a counting semaphore initialized to $4$). By the Pigeonhole Principle, at least one philosopher is guaranteed to get both chopsticks.
2. **Asymmetric Pickup (Odd–Even Rule):**
   * **Odd-numbered** philosophers pick up their **left** chopstick first, then their **right**.
   * **Even-numbered** philosophers pick up their **right** chopstick first, then their **left**.
   * *Why it works:* Breaks the circular wait symmetry!
3. **Atomic Pickup (All-or-Nothing):** Allow a philosopher to pick up chopsticks *only if both* are available (implemented inside a critical section or [[04 - Monitors, Condition Variables & Deadlock vs Starvation|Monitor]]).

---

## 4. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **In the Producer–Consumer problem, why do we need `mutex` if we already have `empty` and `full` semaphores?**
>    * *Answer:* `empty` and `full` only track *how many* slots are free or occupied. If the buffer is partially full (e.g., $N=5$, `empty=3`, `full=2`), both a Producer and a Consumer could pass `wait(empty)` and `wait(full)` simultaneously and corrupt the buffer's pointers (`in`/`out`). `mutex` ensures only one modifies the buffer at a time.
> 2. **In the First Readers–Writers solution, why does only the *first* reader call `wait(rw_mutex)` and only the *last* reader call `signal(rw_mutex)`?**
>    * *Answer:* Because readers do not conflict with each other. Once the first reader locks out writers, any number of subsequent readers can enter freely. Only when `read_count` drops back to `0` is it safe to let a waiting writer in.
> 3. **How does the Asymmetric (Odd–Even) solution prevent deadlock in the Dining Philosophers problem?**
>    * *Answer:* Deadlock happens when every philosopher holds one chopstick and waits in a circle for the next. Making even and odd philosophers grab chopsticks in opposite orders breaks the **Circular Wait** condition.

---

**Next Chapter:** [[04 - Monitors, Condition Variables & Deadlock vs Starvation]]