# 04 - Segmentation & Segmentation with Paging

> [!abstract] Chapter Overview
> While **Paging** is purely a hardware-driven, fixed-size division of memory that ignores how a program is structured, **Segmentation** supports the **programmer's logical view of memory**—dividing a program into meaningful, variable-sized modules (code, stack, heap, subroutines). This chapter covers **Segmentation**, compares **Paging vs. Segmentation**, and explains how **Segmentation with Paging** combines the best of both worlds.

**Previous Chapter:** [[03 - Paging & Page Table Architectures]]

---

## 1. Segmentation

Programmers do not think of memory as a flat array of bytes or arbitrary $4\text{ KB}$ pages. Instead, a program is naturally a collection of **variable-sized logical units (Segments)** such as:
* Main program (Code)
* Subroutines / Functions
* Global Data / Symbol Table
* Stack
* Heap

In **Segmentation**, the logical address space is a collection of these **variable-sized segments**. Each segment has a name (or **Segment Number**, $s$) and a **length (Limit)**.

### Logical Address Structure & Hardware Translation
A logical address in Segmentation is a **two-tuple**:
$$\text{Logical Address} = \langle s, d \rangle$$
Where:
* **$s$ (Segment Number):** Indexes into the process's **Segment Table**.
* **$d$ (Offset):** Byte offset within that segment.

Each entry in the **Segment Table** contains two fields:
1. **Base:** The starting physical RAM address where the segment resides.
2. **Limit:** The exact **length** of the segment.

```mermaid
flowchart LR
    CPU[CPU] -->|Logical Address: s | d| SPLIT((Split))
    SPLIT -->|Segment Number s| ST[Segment Table<br/><i>Limit | Base</i>]
    ST -->|Limit| CMP{Is d < Limit?}
    SPLIT -->|Offset d| CMP
    CMP -->|No| TRAP[Trap to OS:<br/>Segmentation Fault]
    CMP -->|Yes| ADD((+ Base))
    ST -->|Base| ADD
    ADD -->|Physical Address| RAM[Physical Memory / RAM]

    style TRAP fill:#c53030,stroke:#742a2a,color:#ffffff
```

> [!example] Worked Segmentation Translation
> Suppose a process has the following **Segment Table**:
>
> | Segment ($s$) | Base | Limit |
> | :---: | :---: | :---: |
> | $0$ | $1400$ | $1000$ |
> | $1$ | $6300$ | $400$ |
> | $2$ | $4300$ | $400$ |
>
> * **Translate $\langle 0, 430 \rangle$:** Is $430 < 1000$? **Yes.** $\text{Physical Address} = 1400 + 430 = \mathbf{1830}$.
> * **Translate $\langle 1, 500 \rangle$:** Is $500 < 400$? **No!** $\implies$ **Trap to OS (Segmentation Fault / Addressing Error)**.

### Advantages & Disadvantages of Pure Segmentation
* **Advantages:**
  * **Natural Protection & Sharing:** Because each segment represents a logical unit (e.g., a read-only Code segment or a shared library), it is very easy to assign Read/Write/Execute permissions or share a single segment across multiple processes.
  * **No Internal Fragmentation:** Each segment is allocated the *exact* size it needs.
* **Disadvantages:**
  * **External Fragmentation:** Because segments have **variable sizes**, allocating and freeing them in physical RAM leaves scattered holes (just like Variable Partitioning), requiring expensive compaction.

---

## 2. Paging vs. Segmentation

| Feature | Paging | Segmentation |
| :--- | :--- | :--- |
| **Block Size** | **Fixed size** (e.g., $4\text{ KB}$), determined by hardware/OS | **Variable size**, determined by the user/compiler |
| **User / Programmer View** | **Invisible** to the programmer (arbitrary cuts) | **Visible** to the programmer (logical modules: code, stack, heap) |
| **Logical Address Split** | Page Number ($p$) + Offset ($d$) | Segment Number ($s$) + Offset ($d$) |
| **Hardware Table** | **Page Table** (stores Frame Number $f$) | **Segment Table** (stores **Base** and **Limit**) |
| **Internal Fragmentation** | **Yes** (only in the last page, avg. $\frac{1}{2}$ page) | **No** |
| **External Fragmentation** | **No** (completely eliminated) | **Yes** (variable-sized blocks leave holes) |
| **Protection & Sharing** | Harder (a single page may mix code and data) | **Easy & Natural** (each segment has one logical purpose) |

---

## 3. Segmentation with Paging (Paged Segmentation)

Both pure Paging and pure Segmentation have a flaw:
* Pure Paging lacks logical structure for clean protection/sharing.
* Pure Segmentation suffers from **External Fragmentation**.

**Segmentation with Paging** (pioneered by Multics and used in the **Intel x86** architecture) combines both schemes to get the **best of both worlds**:
1. The user's logical address space is first divided into **variable-sized Segments** (giving clean logical modularity, sharing, and protection).
2. Instead of placing an entire segment contiguously in physical RAM, **each segment is itself divided into fixed-size Pages**!
3. Thus, each entry in the **Segment Table** points to a **Page Table** for that segment (rather than a raw physical base address).

### Two-Step Address Translation
The CPU generates a logical address $\langle s, d \rangle$, where the offset $d$ is further split into a **Page Number ($p$)** and a **Page Offset ($d'$)** within that segment:

$$\text{Logical Address} = \langle s, \underbrace{p, d'}_{d} \rangle$$

```mermaid
flowchart LR
    CPU[CPU: s | p | d'] --> ST[Segment Table<br/><i>Check Limit & Get Page Table Base</i>]
    ST -->|Segment's Page Table| PT[Page Table for Segment s<br/><i>Index by p → Get Frame f</i>]
    PT -->|Frame Number f| COMB((Combine))
    CPU -->|Page Offset d'| COMB
    COMB -->|Physical Address: f | d'| RAM[Physical Memory / RAM]
```

### Summary of Benefits & Trade-offs
* **Benefits:**
  * **Zero External Fragmentation** (RAM is allocated in fixed-size frames).
  * **Logical Modularity, Protection, and Sharing** at the segment level.
  * Segments no longer need to be stored contiguously in RAM.
* **Trade-offs:**
  * Slightly higher hardware complexity and **extra memory lookup overhead** (Segment Table $\to$ Page Table $\to$ RAM, mitigated in practice by the **TLB**).
  * Minor **Internal Fragmentation** in the last page of each segment.

---

## 4. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **Why does a Segment Table entry require a `Limit` field, whereas a standard Page Table entry does not?**
>    * *Answer:* Because **Pages** all have the exact same fixed size (known by the hardware), so any $n$-bit offset $d$ is automatically within bounds. **Segments** have *variable* sizes, so the MMU must check $d < \text{Limit}$ on every access to prevent out-of-bounds memory access.
> 2. **How does Segmentation with Paging eliminate External Fragmentation?**
>    * *Answer:* Instead of allocating a large contiguous block of RAM for an entire variable-sized segment, it breaks each segment into fixed-size **pages** that can be placed into any free **frames** anywhere in physical RAM.
> 3. **Why is sharing a code library easier in Segmentation than in pure Paging?**
>    * *Answer:* In Segmentation, the entire library lives in its own dedicated segment, so multiple processes simply point one entry in their Segment Tables to the same Base/Limit with Read+Execute permissions. In pure Paging, code and data can accidentally straddle the same fixed-size page boundary.

---
