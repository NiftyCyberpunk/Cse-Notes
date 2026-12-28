# Virtual Memory, Demand Paging & Page Faults

> [!abstract] Chapter Overview
> In earlier memory management schemes, an entire program had to be loaded into physical RAM before it could run. **Virtual Memory** removes this restriction by separating the user's **logical memory** from **physical memory**—allowing processes to execute even when only a small fraction of their code is currently in RAM. This chapter covers **Virtual Memory fundamentals**, **Demand Paging**, the **Page Fault handling sequence**, and **Effective Access Time (EAT)**.

---

## 1. Introduction to Virtual Memory

In practice, programs rarely need their entire code in RAM at the same time:
* Error-handling routines almost never execute.
* Arrays, lists, and tables are often allocated far more memory than they actually use.
* Certain program features or options are rarely invoked.

**Virtual Memory** is a technique that allows the execution of processes that are **not completely in main memory**. The OS keeps active parts of a program in **RAM** and leaves the inactive parts on **secondary storage (disk/swap space)**, loading them automatically only when needed.

### Key Benefits of Virtual Memory
1. **Programs Larger Than Physical RAM:** Programmers are no longer constrained by the amount of physical memory installed (e.g., running a $16\text{ GB}$ game on an $8\text{ GB}$ RAM machine).
2. **Higher Degree of Multiprogramming:** Since each process takes up fewer physical frames, **more processes** can reside in RAM simultaneously, boosting CPU utilization and throughput.
3. **Less I/O Overhead:** Less disk I/O is needed to load or swap user programs into memory, making programs start faster.
4. **Easy Sharing:** Virtual memory makes it trivial for processes to share files, libraries, and memory spaces (via shared page table mappings).

---

## 2. Demand Paging

**Demand Paging** is the most common way to implement Virtual Memory. It is similar to a standard paging system with swapping, except it uses a **Lazy Swapper (Pager)**:
* **Never bring a page into physical RAM unless it is actually demanded (referenced) by the CPU.**
* **Pure Demand Paging:** Start executing a process with **zero pages in memory**. The very first instruction immediately triggers a page fault, bringing in the first page, and so on.

### Hardware Support: The Valid–Invalid Bit
To distinguish between pages currently in **RAM** and pages still on **Disk**, each Page Table Entry (PTE) uses a **Valid–Invalid Bit**:
* **`v` (Valid):** The page is both **legal** and **currently in physical RAM**.
* **`i` (Invalid):** Either the page is **not valid** (outside the process's legal address space) **OR** it is valid, **but currently stored on disk** (not yet loaded into RAM).

---

## 3. Page Faults

When the CPU tries to access a page whose Page Table Entry is marked **`i` (Invalid)**, the MMU hardware cannot translate it and triggers a **Page Fault Trap** to the Operating System.

### Step-by-Step Page Fault Handling Sequence

```mermaid
flowchart TB
    S1[1. CPU references page p<br/>MMU checks Page Table] --> S2[2. Bit is 'i' Invalid<br/>Triggers Trap to OS]
    S2 --> S3{3. OS checks internal table:<br/>Is address legal?}
    S3 -->|Illegal Address| TERM[Terminate Process<br/>Segmentation Fault]
    S3 -->|Legal, on Disk| S4[4. Find a free frame in RAM<br/><i>or evict a victim page</i>]
    S4 --> S5[5. Schedule Disk I/O to read<br/>page from Backing Store → Frame]
    S5 --> S6[6. Update Page Table: set frame f & bit = 'v'<br/>Restart the trapped instruction]

    style TERM fill:#c53030,stroke:#742a2a,color:#ffffff
```

1. **Check Internal Table:** The OS inspects an internal table (stored in the PCB) to decide whether the memory reference was:
   * **Invalid (Illegal):** Terminate the process (Segmentation Fault).
   * **Valid, just not in memory:** Proceed to load it from disk.
2. **Find a Free Frame:** The OS obtains a free physical frame from the **free-frame list** (if RAM is full, a **Page Replacement Algorithm** must evict an existing page first).
3. **Disk Read:** The OS schedules a disk operation to read the desired page from the backing store into the newly allocated frame. *(While waiting for disk I/O, the CPU switches to another ready process).*
4. **Update Tables:** Once the disk read completes, the OS updates the internal table and the **Page Table** to indicate the page is now in memory (sets bit to **`v`** and records Frame Number $f$).
5. **Restart Instruction:** The OS restarts the exact machine instruction that was interrupted by the trap. This time, the page is in RAM, and execution continues seamlessly!

---

## 4. Performance of Demand Paging (Effective Access Time)

Because accessing a **disk** is orders of magnitude slower than accessing **RAM** (milliseconds vs. nanoseconds), even a tiny page-fault rate can severely degrade performance.

Let:
* $p$ = **Page Fault Rate** ($0 \le p \le 1$, where $p = 0$ means no page faults and $p = 1$ means every reference is a fault).
* $ma$ = **Memory Access Time** (RAM access time).
* $pft$ = **Page Fault Service Time** (trap overhead + disk read time + restart overhead).

The **Effective Access Time (EAT)** is:
$$\text{EAT} = (1 - p) \times ma + p \times pft$$

> [!example] Worked EAT Calculation
> Suppose:
> * Memory access time $ma = 200\text{ ns}$
> * Average page-fault service time $pft = 8\text{ ms} = 8,000,000\text{ ns}$
> * Page fault rate $p = \frac{1}{1000} = 0.001$ (1 fault every 1,000 memory accesses)
>
> $$\text{EAT} = (1 - 0.001) \times 200 + 0.001 \times 8,000,000$$
> $$\text{EAT} = 199.8 + 8000 = \mathbf{8199.8\text{ ns}} \approx 8.2\ \mu\text{s}$$
>
> **Takeaway:** A seemingly tiny $0.1\%$ page-fault rate caused a **$40\times$ slowdown**! To keep performance degradation under $10\%$, the page-fault rate must be kept extremely low (typically $p < 0.0000025$, or less than $1$ fault per $400,000$ accesses).

---

## 5. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **What does the Invalid (`i`) bit in a Demand Paging Page Table Entry indicate?**
>    * *Answer:* It indicates **either** that the address is illegal (outside the process's logical address space) **or** that the page is legal, but currently resides on disk rather than in physical RAM. The OS checks the PCB's internal table to tell the difference.
> 2. **What is the difference between a Swapper and a Pager?**
>    * *Answer:* A **Swapper** manipulates *entire processes* between RAM and disk. A **Pager** (Lazy Swapper) manipulates individual *pages* of a process, loading them into RAM only when demanded.
> 3. **Why must the Page Fault Rate ($p$) be kept extraordinarily low in Demand Paging?**
>    * *Answer:* Because disk I/O (milliseconds) is tens of thousands of times slower than RAM access (nanoseconds). Even a $0.1\%$ page fault rate can slow down a system by $40\times$ or more.

---

**Next Chapter:** [[02 - Page Replacement Algorithms]]