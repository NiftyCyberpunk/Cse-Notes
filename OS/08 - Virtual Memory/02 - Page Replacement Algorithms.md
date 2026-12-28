# Page Replacement Algorithms

> [!abstract] Chapter Overview
> When a **Page Fault** occurs and **no free frames** are left in physical RAM, the Operating System must choose an existing page in RAM to evict (swap out to disk) to make room for the incoming page. The goal of a **Page Replacement Algorithm** is to select the **victim frame** that results in the **lowest possible Page Fault Rate**. This chapter covers the **Dirty Bit optimization** and all **6 classic replacement algorithms**.

**Previous Chapter:** [[01 - Virtual Memory, Demand Paging & Page Faults]]

---

## 1. Page Replacement Fundamentals & The Dirty Bit

When RAM is full and a page fault occurs, the OS performs **four steps**:
1. Find the desired page on disk.
2. Find a free frame—if none exists, run a **Page Replacement Algorithm** to select a **victim frame**.
3. Write the victim frame to disk *(if needed)* and update its Page Table entry to Invalid (`i`).
4. Read the desired page into the newly freed frame, update the Page Table to Valid (`v`), and restart the process.

### Optimization: The Modify (Dirty) Bit
Writing a victim page back to disk doubles the disk I/O time of a page fault. To avoid unnecessary writes, hardware associates a **Modify Bit (Dirty Bit)** with every page:
* **`Dirty = 0` (Clean):** The page has **not** been modified since it was loaded from disk. Its copy on disk is still identical $\implies$ **Simply overwrite it in RAM without writing to disk!** (Saves $50\%$ of disk I/O).
* **`Dirty = 1` (Modified):** The page was written to while in RAM $\implies$ **Must be written back to disk** before eviction.

---

## Shared Reference String (For Worked Traces)

To compare **FIFO**, **Optimal**, and **LRU** fairly, we trace all three on the **exact same reference string** with **$3$ Physical Frames**:

$$\text{Reference String: } \mathbf{7, 0, 1, 2, 0, 3, 0, 4, 2, 3, 0, 3, 2} \quad (13 \text{ references})$$

---

## 2. First-In, First-Out (FIFO)

* **Rule:** Evict the **oldest page** in memory (the one that was brought in earliest). Implemented using a simple FIFO queue.

### Worked Trace (FIFO, 3 Frames)

| Ref | `7` | `0` | `1` | `2` | `0` | `3` | `0` | `4` | `2` | `3` | `0` | `3` | `2` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **F1** | 7 | 7 | 7 | **2** | 2 | 2 | 2 | **4** | 4 | 4 | **0** | 0 | 0 |
| **F2** | - | 0 | 0 | 0 | 0 | **3** | 3 | 3 | **2** | 2 | 2 | 2 | 2 |
| **F3** | - | - | 1 | 1 | 1 | 1 | **0** | 0 | 0 | **3** | 3 | 3 | 3 |
| **Status** | **F** | **F** | **F** | **F** | Hit | **F** | **F** | **F** | **F** | **F** | **F** | Hit | Hit |

* **Total Page Faults:** **$10$** (Hit Ratio: $\frac{3}{13}$)

> [!warning] Belady's Anomaly
> Intuitively, giving a process **more** physical RAM frames should *reduce* page faults. However, **FIFO suffers from Belady's Anomaly**: for certain reference strings (e.g., `1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5`), **increasing the number of frames actually INCREASES the number of page faults!** (e.g., $9$ faults with $3$ frames vs. $10$ faults with $4$ frames).

---

## 3. Optimal Page Replacement (OPT / Belady's Algorithm)

* **Rule:** Evict the page that **will NOT be used for the longest period of time in the future**.
* **Properties:** Provably achieves the **lowest possible page-fault rate** for a fixed number of frames, and **never suffers from Belady's Anomaly**.

### Worked Trace (Optimal, 3 Frames)

| Ref | `7` | `0` | `1` | `2` | `0` | `3` | `0` | `4` | `2` | `3` | `0` | `3` | `2` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **F1** | 7 | 7 | 7 | **2** | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 |
| **F2** | - | 0 | 0 | 0 | 0 | 0 | 0 | **4** | 4 | 4 | **0** | 0 | 0 |
| **F3** | - | - | 1 | 1 | 1 | **3** | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| **Status** | **F** | **F** | **F** | **F** | Hit | **F** | Hit | **F** | Hit | Hit | **F** | Hit | Hit |

* **Total Page Faults:** **$7$** *(Theoretical Minimum!)*
* **Limitation:** **Impossible to implement** in a real OS because it requires **future knowledge** of the reference string. It is used purely as a **benchmark** to evaluate practical algorithms.

---

## 4. Least Recently Used (LRU)

* **Rule:** Uses the **recent past** as an approximation of the near future—evict the page that has **not been used for the longest period of time**.
* **Properties:** Very close to Optimal in performance; **never suffers from Belady's Anomaly** (it is a *Stack Algorithm*).

### Worked Trace (LRU, 3 Frames)

| Ref | `7` | `0` | `1` | `2` | `0` | `3` | `0` | `4` | `2` | `3` | `0` | `3` | `2` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **F1** | 7 | 7 | 7 | **2** | 2 | 2 | 2 | **4** | 4 | 4 | **0** | 0 | 0 |
| **F2** | - | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | **3** | 3 | 3 | 3 |
| **F3** | - | - | 1 | 1 | 1 | **3** | 3 | 3 | **2** | 2 | 2 | 2 | 2 |
| **Status** | **F** | **F** | **F** | **F** | Hit | **F** | Hit | **F** | **F** | **F** | **F** | Hit | Hit |

* **Total Page Faults:** **$9$**

### Implementing True LRU (High Hardware Overhead)
1. **Counters:** Associate a timestamp/counter with every page table entry; update it on *every* memory reference. On eviction, scan all entries to find the smallest timestamp.
2. **Stack:** Maintain a doubly linked list of page numbers. On every reference, move the referenced page to the top; the bottom page is always the LRU victim.
* *Drawback:* Updating a counter or moving pointers on **every single CPU memory access** is too slow without specialized hardware. Therefore, real OSes use **LRU Approximations** (Second Chance / Clock).

---

## 5. Second Chance & Clock Algorithm (LRU Approximations)

Because true LRU is expensive, modern OSes approximate it using a single hardware **Reference Bit (`R`)** per page:
* Whenever a page is referenced (read or written), the MMU hardware automatically sets **`R = 1`**.

### Second Chance Algorithm
A modified **FIFO** queue that inspects the oldest page's Reference Bit:
* If **`R == 0`**: Evict this page immediately (it is both old *and* unused recently).
* If **`R == 1`**: Give it a **second chance**—reset its reference bit to **`R = 0`**, move it to the **back** of the FIFO queue, and check the next page.

### Clock Algorithm (Circular Implementation)
The **Clock Algorithm** is simply the efficient **circular-queue implementation** of Second Chance—avoiding the overhead of moving nodes in a list by using a rotating **clock hand (pointer)**:

```mermaid
flowchart LR
    H[Clock Hand Pointer] --> P1["Page A (R=1)<br/><i>Set R=0, Advance</i>"]
    P1 --> P2["Page B (R=1)<br/><i>Set R=0, Advance</i>"]
    P2 --> P3["Page C (R=0)<br/><i>EVICT VICTIM!</i>"]
    P3 --> P1

    style P3 fill:#c53030,stroke:#742a2a,color:#ffffff
```

* When a page fault occurs, the clock hand sweeps clockwise:
  * If `R == 1` $\implies$ Set `R = 0` and advance the hand.
  * If `R == 0` $\implies$ **Evict this page**, place the new page here (with `R = 1`), and advance the hand.
* *(Worst case: if all pages have `R = 1`, the hand clears them all in one full sweep and evicts the first one it started on—degenerating to FIFO).*

---

## 6. Least Frequently Used (LFU)

* **Rule:** Keep a **usage counter** for each page in RAM. When a replacement is needed, evict the page with the **smallest reference count** (assuming an actively used page should have a large count).
* **Major Flaw:** A page that was used *heavily* during the initial startup phase of a program builds up a massive counter and **stays stuck in RAM forever**, even if it is never needed again.
* **Fix:** Periodically **right-shift** (divide by $2$) all counters to decay old usage counts over time.

---

## 7. Master Comparison: All 6 Page Replacement Algorithms

| Algorithm | Basis for Eviction | Belady's Anomaly? | Overhead / Complexity | Practical Usage |
| :--- | :--- | :---: | :---: | :--- |
| **FIFO** | Oldest page in RAM | **Yes** | Very Low | Rarely used alone (poor performance) |
| **Optimal (OPT)** | Farthest future use | **No** | Impossible (needs future) | Theoretical benchmark only |
| **LRU** | Longest time since last use | **No** | High (hardware/pointer cost) | Ideal practical model; approximated in OSes |
| **Second Chance / Clock** | Oldest with `R == 0` | **Yes** *(rare)* | **Low** (1 bit + pointer) | **Widely used** in Linux, Windows, BSD |
| **LFU** | Lowest reference count | **No** | Moderate (counters + decay) | Specialized caches (databases, CDNs) |

---

## 8. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **How does the Modify (Dirty) Bit reduce page-fault overhead?**
>    * *Answer:* If a victim page's Dirty Bit is `0` (unmodified), its copy on disk is already up to date—so the OS skips writing it back to disk, cutting disk I/O in half.
> 2. **What is Belady's Anomaly, and why does LRU never suffer from it?**
>    * *Answer:* Belady's Anomaly is the counterintuitive phenomenon where adding *more* RAM frames causes *more* page faults (seen in FIFO). **LRU** (and Optimal) are **Stack Algorithms**: the set of pages in RAM with $n$ frames is always a strict subset of the pages in RAM with $n + 1$ frames, making the anomaly mathematically impossible.
> 3. **In the Clock Algorithm, what happens if every single page currently in RAM has its Reference Bit `R = 1`?**
>    * *Answer:* The clock hand sweeps through every frame, resetting each `R` from `1` to `0`, until it returns to its starting frame (which now has `R = 0`) and evicts it.

---

**Next Chapter:** [[03 - Frame Allocation, Locality & Thrashing]]