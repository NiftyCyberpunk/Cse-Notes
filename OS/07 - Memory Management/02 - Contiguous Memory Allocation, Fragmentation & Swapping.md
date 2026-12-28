# Contiguous Memory Allocation, Fragmentation & Swapping

> [!abstract] Chapter Overview
> In **Contiguous Memory Allocation**, each process is contained in a **single, unbroken (contiguous) section of physical RAM**. While simple to manage with Base and Limit registers, contiguous allocation suffers from wasted memory called **Fragmentation**. This chapter covers **Fixed vs. Variable Partitioning**, dynamic allocation strategies (**First Fit, Best Fit, Worst Fit**), **Internal vs. External Fragmentation**, **Compaction**, and **Swapping**.

**Previous Chapter:** [[01 - Memory Management Fundamentals & Address Translation]]

---

## 1. Contiguous Memory Allocation

Main memory is usually divided into two partitions:
1. **Resident Operating System:** Usually held in low memory (along with the interrupt vector).
2. **User Processes:** Held in high memory, where each process occupies a single contiguous block of physical addresses.

There are two classic schemes for dividing user memory into contiguous partitions: **Fixed Partitioning** and **Variable Partitioning**.

---

## 2. Fixed Partitioning vs. Variable Partitioning

### 2.1 Fixed (Static) Partitioning
* Memory is divided into a **fixed number of partitions** at system boot time.
* Partition sizes may be **equal** or **unequal**, but their boundaries never change.
* **One process per partition:** Even if a $2\text{ MB}$ process is placed in an $8\text{ MB}$ partition, the remaining $6\text{ MB}$ cannot be used by any other process.
* **Limitations:**
  * **Internal Fragmentation:** Unused space *inside* an allocated partition is wasted.
  * **Fixed Degree of Multiprogramming:** The maximum number of concurrent processes is strictly capped by the number of partitions.
  * **Process Size Limit:** A process larger than the largest partition cannot run.

### 2.2 Variable (Dynamic) Partitioning
* Partitions are **created dynamically** at runtime to match the **exact size** of each incoming process.
* Initially, all of user RAM is one giant block of free memory called a **Hole**.
* As processes enter and terminate, memory becomes a checkerboard of allocated blocks and free **holes** of various sizes. When two adjacent holes become free, the OS **coalesces (merges)** them into a single larger hole.

### Comparison Table

| Feature | Fixed Partitioning | Variable Partitioning |
| :--- | :--- | :--- |
| **Partition Size** | Fixed at boot time | Dynamically matches exact process size |
| **Degree of Multiprogramming** | Limited by number of partitions | Dynamic (limited only by total RAM) |
| **Primary Fragmentation** | **Internal Fragmentation** | **External Fragmentation** |
| **Implementation** | Very simple | More complex (requires tracking free holes) |

---

## 3. Dynamic Storage Allocation Strategies

When a new process arrives in **Variable Partitioning**, the OS must choose which free **hole** to allocate to it. There are three classic strategies:

1. **First Fit:** Allocate the **first** hole that is big enough. Searching can start either at the beginning of the set of holes or where the previous search ended (*Next Fit*).
   * *Pros:* **Fastest** execution.
2. **Best Fit:** Allocate the **smallest** hole that is big enough. Must search the *entire* list (unless ordered by size).
   * *Pros:* Leaves minimal leftover space in the chosen hole.
   * *Cons:* Slower; tends to create tiny, unusable slivers of memory.
3. **Worst Fit:** Allocate the **largest** hole available. Must also search the entire list.
   * *Pros:* Leftover hole is usually still large enough to be useful for another process.
   * *Cons:* Slower; quickly breaks up large holes needed by big processes.

> [!example] Worked Trace: First Fit vs. Best Fit vs. Worst Fit
> Suppose we have 5 free memory holes (in order): **`100 KB`, `500 KB`, `200 KB`, `300 KB`, `600 KB`**.
> Four processes arrive in sequence: **$P_1 (212\text{ KB})$, $P_2 (417\text{ KB})$, $P_3 (112\text{ KB})$, $P_4 (426\text{ KB})$**.
>
> * **First Fit:**
>   * $P_1 (212) \to 500\text{ KB}$ hole (leaves $288\text{ KB}$)
>   * $P_2 (417) \to 600\text{ KB}$ hole (leaves $183\text{ KB}$)
>   * $P_3 (112) \to 288\text{ KB}$ leftover hole (leaves $176\text{ KB}$)
>   * $P_4 (426) \to$ **Must Wait!** (No single hole $\ge 426\text{ KB}$)
> * **Best Fit:**
>   * $P_1 (212) \to 300\text{ KB}$ hole (leaves $88\text{ KB}$)
>   * $P_2 (417) \to 500\text{ KB}$ hole (leaves $83\text{ KB}$)
>   * $P_3 (112) \to 200\text{ KB}$ hole (leaves $88\text{ KB}$)
>   * $P_4 (426) \to 600\text{ KB}$ hole (leaves $174\text{ KB}$) — **All 4 processes allocated!**
> * **Worst Fit:**
>   * $P_1 (212) \to 600\text{ KB}$ hole (leaves $388\text{ KB}$)
>   * $P_2 (417) \to 500\text{ KB}$ hole (leaves $83\text{ KB}$)
>   * $P_3 (112) \to 388\text{ KB}$ leftover hole (leaves $276\text{ KB}$)
>   * $P_4 (426) \to$ **Must Wait!**
>
> *In general simulations, **First Fit** and **Best Fit** are both better than **Worst Fit** in terms of storage utilization, and **First Fit** is generally the fastest.*

---

## 4. Internal vs. External Fragmentation

```mermaid
flowchart TB
    subgraph INT [Internal Fragmentation - Fixed Partition]
        direction LR
        P_ALLOC[Process: 6 MB] --- W_IN[Wasted: 2 MB<br/><i>Inside 8 MB Partition</i>]
    end

    subgraph EXT [External Fragmentation - Variable Partition]
        direction LR
        H1[Free: 100 KB] --- PA[P1] --- H2[Free: 150 KB] --- PB[P2] --- H3[Free: 100 KB]
    end

    style W_IN fill:#c05621,stroke:#7b341e,color:#ffffff
    style H1 fill:#2b6cb0,stroke:#1a365d,color:#ffffff
    style H2 fill:#2b6cb0,stroke:#1a365d,color:#ffffff
    style H3 fill:#2b6cb0,stroke:#1a365d,color:#ffffff
```

| Feature | Internal Fragmentation | External Fragmentation |
| :--- | :--- | :--- |
| **Definition** | Memory allocated to a process is **slightly larger** than requested; the unused space *inside* the partition is wasted. | **Total free memory** is enough to satisfy a request, but it is **not contiguous** (scattered into small holes). |
| **Where It Occurs** | **Fixed Partitioning** (and the last page of Paging) | **Variable Partitioning** and **Segmentation** |
| **Example** | $6\text{ MB}$ process in an $8\text{ MB}$ partition $\implies 2\text{ MB}$ wasted inside. | Three scattered $100\text{ KB}$ holes ($300\text{ KB}$ total) cannot fit a $250\text{ KB}$ process. |
| **Solution** | Variable partitioning (or smaller block/page sizes) | **Compaction** or **Non-Contiguous Allocation** ([[03 - Paging & Page Table Architectures\|Paging]]) |

> [!info] The 50-Percent Rule
> Statistical analysis of **First Fit** reveals that, given $N$ allocated blocks, another **$0.5N$ blocks** will be lost to external fragmentation—meaning roughly **$1/3$ of memory** can become unusable!

---

## 5. Compaction

**Compaction** is a technique to eliminate **External Fragmentation** by shuffling all running processes in RAM to one end of memory, placing **all free holes together into one large contiguous block**.

```mermaid
flowchart LR
    subgraph BEFORE [Before Compaction - Fragmented]
        direction TB
        B_OS[OS] --- B_P1[P1] --- B_H1[Free 100K] --- B_P2[P2] --- B_H2[Free 150K]
    end

    BEFORE -->|Compaction| AFTER

    subgraph AFTER [After Compaction - Contiguous Free Space]
        direction TB
        A_OS[OS] --- A_P1[P1] --- A_P2[P2] --- A_H[Single Free Block: 250K]
    end
```

* **Strict Requirement:** Compaction is **possible ONLY if Address Binding is dynamic (Execution-Time Binding)**. If addresses were bound at compile time or load time, moving a process in RAM would break all of its memory pointers.
* **Disadvantage:** **Very expensive** in CPU time and I/O overhead—copying gigabytes of active RAM pauses the system. Because of this, modern OSes avoid compaction by using **Paging** (non-contiguous allocation).

---

## 6. Swapping

**Swapping** allows a process to be **temporarily moved out of Main Memory (RAM)** to a **Backing Store** (a fast disk partition or swap file) and later brought back into RAM for continued execution.

* **Swap Out (Roll Out):** Move a lower-priority or idle process from RAM $\to$ Disk to free up memory.
* **Swap In (Roll In):** Move a process from Disk $\to$ RAM when it is ready to run again.

```mermaid
flowchart LR
    subgraph RAM [Main Memory - RAM]
        OS[Operating System]
        US[User Space<br/>Process P1]
    end

    subgraph DISK [Backing Store - Disk / Swap]
        P2[Process P2]
    end

    RAM -->|Swap Out P1| DISK
    DISK -->|Swap In P2| RAM
```

### Swapping Performance & Transfer Time
The major bottleneck in swapping is **disk transfer time**, which is directly proportional to the amount of memory swapped:
$$\text{Transfer Time} = \frac{\text{Process Size}}{\text{Disk Transfer Rate}}$$

> [!example] Transfer Time Calculation
> Suppose a $100\text{ MB}$ process is swapped to a hard disk with a transfer rate of $50\text{ MB/sec}$:
> $$\text{Transfer Time} = \frac{100\text{ MB}}{50\text{ MB/sec}} = 2\text{ seconds} = 2000\text{ ms}$$
> *Adding latency and swapping another $100\text{ MB}$ process back in takes over **$4\text{ seconds}$**—an eternity compared to a $10\text{ ms}$ CPU time quantum!*

* **Modern Systems:** Standard full-process swapping is rarely used today because it is too slow. Instead, modern OSes (Linux, Windows, macOS) use a modified version of swapping called **Demand Paging** (swapping only individual $4\text{ KB}$ **pages** rather than entire processes).

---

## 7. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **What is the fundamental difference between Internal Fragmentation and External Fragmentation?**
>    * *Answer:* **Internal Fragmentation** is wasted space *inside* an allocated memory partition (common in Fixed Partitioning). **External Fragmentation** is wasted space *between* allocated partitions—total free RAM is sufficient, but it is split into non-contiguous holes too small to fit a waiting process (common in Variable Partitioning).
> 2. **Why does Compaction strictly require Execution-Time Address Binding?**
>    * *Answer:* Compaction physically relocates running processes to new RAM addresses. Only Execution-Time Binding (via the MMU's Base Register) allows a process's physical addresses to be updated dynamically without crashing.
> 3. **Why do modern operating systems avoid full-process Swapping?**
>    * *Answer:* Copying an entire process (hundreds of MBs or GBs) to and from disk takes seconds, which is orders of magnitude slower than CPU context switching. Modern OSes swap small fixed-size **pages** instead.

---

**Next Chapter:** [[03 - Paging & Page Table Architectures]]