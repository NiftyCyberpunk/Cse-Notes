# 03 - Frame Allocation, Locality & Thrashing

> [!abstract] Chapter Overview
> Deciding *which* page to replace is only half the battle—the OS must also decide **how many physical frames** to give each running process. If processes receive too few frames, the system collapses into **Thrashing**, spending more time swapping pages than executing instructions. This chapter covers **Frame Allocation**, **Locality of Reference**, **Thrashing**, and the **Working Set Model**.

**Previous Chapter:** [[02 - Page Replacement Algorithms]]

---

## 1. Frame Allocation

Given a fixed pool of $m$ free physical frames in RAM and $n$ running processes, how should the OS divide the frames?

### Minimum Number of Frames
* Every process must be allocated at least a **minimum number of frames** defined by the **computer architecture** (not the OS).
* *Why?* A single machine instruction may need to reference multiple pages simultaneously (e.g., 1 page for the instruction itself + 2 pages for source/destination operands). If a process has fewer frames than required by a single instruction, it will page-fault infinitely before completing even one instruction!

### Two Core Allocation Algorithms
1. **Equal Allocation:**
   * Divide $m$ frames equally among $n$ processes: each process gets $\lfloor \frac{m}{n} \rfloor$ frames.
   * *Example:* $100$ frames shared among $5$ processes $\implies 20$ frames each.
   * *Drawback:* Unfair when a tiny $10\text{ KB}$ utility gets the exact same RAM as a massive $2\text{ GB}$ database.
2. **Proportional Allocation:**
   * Allocate frames according to the **size** of each process.
   * Let $s_i$ be the size of process $P_i$, and $S = \sum s_i$. Then the frames allocated to $P_i$ ($a_i$) is:
   $$a_i = \frac{s_i}{S} \times m$$

> [!example] Proportional Allocation Calculation
> Suppose $m = 64$ frames, and two processes $P_1$ ($s_1 = 10\text{ KB}$) and $P_2$ ($s_2 = 127\text{ KB}$) are running ($S = 137\text{ KB}$):
> * $a_1 = \lfloor \frac{10}{137} \times 64 \rfloor = \mathbf{4\text{ frames}}$
> * $a_2 = \lfloor \frac{127}{137} \times 64 \rfloor = \mathbf{59\text{ frames}}$

### Global vs. Local Replacement
When a process page-faults and needs a victim frame, where can it take one from?

| Feature | Global Replacement | Local Replacement |
| :--- | :--- | :--- |
| **Victim Scope** | Can evict a frame belonging to **any process** in RAM | Must evict a frame from **its own** allocated set of frames |
| **Throughput** | **Higher** (idle frames from other processes can be reused) | Lower (cannot borrow unused frames from other processes) |
| **Performance Stability** | **Unpredictable** (one heavy process can steal frames and slow down everyone else) | **Predictable** (a process's page-fault rate is isolated from other processes) |
| **Usage** | **More common** in modern OSes (Linux, Windows) | Used in real-time / strict isolation environments |

---

## 2. Locality of Reference

Why does Virtual Memory work so well in practice even when only a tiny fraction of a program is in RAM? Because of the **Principle of Locality (Locality of Reference)**:
> Programs do **not** access memory randomly—they tend to access the same small cluster of instructions and data repeatedly over short periods of time.

### Two Types of Locality
1. **Temporal Locality (Locality in Time):**
   * If a memory location is referenced now, it is **very likely to be referenced again soon**.
   * *Examples:* Loops (`for`/`while`), frequently called functions, local variables, counters.
2. **Spatial Locality (Locality in Space):**
   * If a memory location is referenced now, **nearby memory locations** are very likely to be referenced soon.
   * *Examples:* Sequential instruction execution, iterating through contiguous arrays (`arr[0], arr[1], arr[2]...`).

---

## 3. Thrashing

If a process does not have enough frames to hold its active pages (its current locality), it will **page-fault immediately**. When it evicts a page to bring in a new one, it evicts a page it *still actively needs*—causing another page fault right away.

> [!warning] Definition of Thrashing
> **Thrashing** is a state of high paging activity where a process spends **more time paging (swapping pages to/from disk) than actually executing CPU instructions**.

### How Thrashing Collapses the System
1. Initially, adding more processes (increasing the **Degree of Multiprogramming**) **increases CPU utilization**.
2. Once RAM becomes overcommitted, processes start stealing frames from each other (under Global Replacement) and page-faulting heavily.
3. Processes queue up waiting for the **disk (paging device)**, causing **CPU utilization to plummet**.
4. **The Death Spiral:** The OS scheduler sees low CPU utilization and thinks, *"The CPU is idle! I should admit even MORE processes!"*—which steals even more frames and makes thrashing catastrophically worse!

```mermaid
flowchart LR
    A[Increase Degree of<br/>Multiprogramming] --> B[Frames per Process<br/>Drop Too Low]
    B --> C[Massive Page Faults<br/>Processes Wait on Disk]
    C --> D[CPU Utilization<br/>Plummets]
    D -->|OS Admits More Processes| A

    style C fill:#c53030,stroke:#742a2a,color:#ffffff
    style D fill:#c05621,stroke:#7b341e,color:#ffffff
```

---

## 4. Preventing Thrashing: The Working Set Model

To prevent thrashing, we must provide each process with **as many frames as it currently needs** to hold its active locality. Peter Denning's **Working Set Model** formalizes this:

* Define a **Working-Set Window ($\Delta$)** — a fixed number of recent page references (e.g., $\Delta = 10,000$ references).
* The **Working Set ($WS_i$)** of process $P_i$ is the set of **unique pages** referenced in the most recent $\Delta$ memory references.
* **Working Set Size ($WSS_i$)** is the number of frames $P_i$ currently needs to run smoothly without thrashing.

### Total System Demand ($D$)
Let $m$ be the total number of available frames in RAM, and $D$ be the total demand for frames across all active processes:
$$D = \sum_{i=1}^{n} WSS_i$$

* **If $D \le m$:** RAM is sufficient—all processes run smoothly with minimal page faults.
* **If $D > m$:** **Thrashing will occur!**
  * **OS Action:** The OS selects one or more processes to **suspend (swap out completely to disk)**, freeing their frames so the remaining processes have enough frames to satisfy their working sets.

> [!tip] Alternative Strategy: Page-Fault Frequency (PFF)
> Tracking the exact Working Set window $\Delta$ is expensive. A more direct approach is **Page-Fault Frequency (PFF)**:
> * Establish an **Upper Bound** and **Lower Bound** on acceptable page-fault rates.
> * If a process's fault rate rises **above the upper bound** $\implies$ **Allocate it another frame**.
> * If its fault rate drops **below the lower bound** $\implies$ **Reclaim a frame** from it and give it to a process that needs it.

---

## 5. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **What is the difference between Temporal Locality and Spatial Locality?**
>    * *Answer:* **Temporal Locality** means recently accessed memory is likely to be accessed *again soon* (e.g., a loop counter). **Spatial Locality** means memory *physically adjacent* to recently accessed memory is likely to be accessed soon (e.g., traversing an array).
> 2. **Why does Thrashing cause CPU utilization to drop sharply?**
>    * *Answer:* Because processes are constantly page-faulting and blocking in the disk I/O queue waiting for pages to be swapped in, leaving the Ready Queue empty and the CPU idle.
> 3. **In the Working Set Model, what should the OS do when total demand $D$ exceeds total available frames $m$ ($D > m$)?**
>    * *Answer:* **Suspend (swap out) one or more processes** to reduce the degree of multiprogramming until $D \le m$, ensuring the remaining active processes have enough frames to hold their working sets.

---

**Next Chapter:** [[04 - Copy-on-Write & Memory-Mapped Files]]