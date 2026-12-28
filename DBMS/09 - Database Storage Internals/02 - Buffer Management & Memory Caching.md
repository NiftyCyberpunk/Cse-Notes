# Buffer Management & Memory Caching

> [!abstract] Chapter Goal
> Understand how the **Buffer Pool Manager** bridges the massive speed gap between **RAM** and **Disk**—tracking cached pages via a **Page Table**, protecting active pages with **Pins** and **Dirty Flags**, and deciding which pages to evict using **Page Replacement Algorithms**.

> [!info] Running Example (Continued from Chapter 1)
> ```sql
> UPDATE users SET city = 'Lucknow' WHERE user_id = 101;
> ```
> In Chapter 1, we saw that row `user_id = 101` lives inside a specific slotted page (say `Page 42`) on disk. In this chapter, we trace how `Page 42` is fetched into the **Buffer Pool**, **pinned**, **modified in RAM**, and marked **dirty**.

---

## 1. Buffer Management

The **Buffer Pool Manager (Buffer Manager)** is the DBMS subsystem responsible for moving fixed-size **Database Pages** between secondary storage (SSD/HDD) and main memory (RAM).

### Why Databases Don't Just Rely on the OS Page Cache
Even though operating systems (like Linux) cache disk files in RAM automatically, DBMS engines manage their own memory pool so they can:
1. **Control Flushing Order for Crash Recovery:** Enforce **Write-Ahead Logging (WAL)**—the OS might flush a dirty data page to disk *before* its log record hits disk, breaking Atomicity and Durability!
2. **Use Smarter Eviction Policies:** The OS uses generic LRU, which gets destroyed by large `Seq Scan`s. A DBMS knows *which* queries are running and can protect hot index pages.
3. **Avoid Double Buffering:** Using `O_DIRECT` (bypassing the OS cache) prevents wasting RAM by storing two copies of the exact same page.

---

## 2. Buffer Pool

The **Buffer Pool** is a large, pre-allocated region of RAM divided into fixed-size slots called **Frames**. Each frame is the **exact same size as a database page** (e.g., $8\text{ KB}$ or $16\text{ KB}$).

### Core In-Memory Data Structures

```text
                Page Table (Hash Map)
          ┌───────────────────────────────┐
          │ Page 42  ──► Frame 0          │
          │ Page 108 ──► Frame 2          │
          └──────────────┬────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────┐
│                 BUFFER POOL (RAM)                        │
├──────────────────┬──────────────────┬────────────────────┤
│ Frame 0 (Page 42)│ Frame 1 (Empty)  │ Frame 2 (Page 108) │
│ pin_count = 1    │ pin_count = 0    │ pin_count = 0      │
│ is_dirty  = TRUE │ is_dirty  = FALSE│ is_dirty  = FALSE  │
└──────────────────┴──────────────────┴────────────────────┘
```

1. **Buffer Pool Array:** Contiguous array of memory **Frames** holding cached pages.
2. **Page Table (Hash Table):** Maps `Page_ID` $\rightarrow$ `Frame_ID` in **$O(1)$** time so the DBMS can instantly check if a page is already in RAM.
3. **Frame Metadata (Buffer Descriptor):** Stored for every frame:
   * **`pin_count` (Reference Counter):** Number of threads/transactions currently using this page.
     * If `pin_count > 0`, the page is **pinned** and **CANNOT be evicted**.
     * When a thread finishes reading/writing the page, it **unpins** it (`pin_count--`).
   * **`is_dirty` (Dirty Flag):** `TRUE` if the page has been modified in RAM since it was read from disk.
     * If a dirty page is evicted, the Buffer Manager **must flush (write) it back to disk first**.
     * If a clean page (`is_dirty = FALSE`) is evicted, it can simply be overwritten in RAM immediately (0 disk writes!).
   * **Latches (R/W Locks):** Short-lived memory locks protecting the page's bytes from simultaneous thread corruption (distinct from transaction-level SQL locks!).

### Step-by-Step Lifecycle of Our Running `UPDATE`
When `UPDATE users SET city = 'Lucknow' WHERE user_id = 101;` executes:
1. Execution engine asks Buffer Manager: *"Give me `Page 42`."*
2. Buffer Manager checks the **Page Table**:
   * **Buffer Hit:** `Page 42` is already in `Frame 0` $\implies$ increment `pin_count` and return pointer to `Frame 0`.
   * **Buffer Miss:** `Page 42` is not in RAM:
     1. Find a free frame (or pick an unpinned victim frame via the **Page Replacement Algorithm**).
     2. If the victim frame is **dirty**, flush it to disk first.
     3. Read `Page 42` from disk into the frame, update the Page Table, set `pin_count = 1`, `is_dirty = FALSE`.
3. Execution engine updates `city = 'Lucknow'` in `Frame 0` and sets **`is_dirty = TRUE`**.
4. Execution engine **unpins** `Frame 0` (`pin_count = 0`).
5. **Crucial Note:** `Page 42` is **NOT** immediately written back to disk on `COMMIT`! It stays dirty in RAM to batch writes—durability is guaranteed by the **WAL / Redo Log** ([[03 - Logging & Crash Recovery]]).

---

## 3. Page Replacement Algorithms

When a **Buffer Miss** occurs and the Buffer Pool is **100% full**, the Buffer Manager must choose an **unpinned (`pin_count == 0`)** frame to evict.

### 1. LRU (Least Recently Used)
* **Rule:** Evict the unpinned page that has not been accessed for the **longest time**.
* **Implementation:** Maintain a doubly linked list of frames; every time a page is accessed, move it to the **Most Recently Used (MRU)** head; evict from the tail.
* **Fatal Flaw — Sequential Flooding:**
  * Suppose a Buffer Pool holds 1,000 pages, and a query runs a `Seq Scan` over a 10,000-page table.
  * Every single scanned page is used **once** and pushed to the MRU head—**evicting all your hot B+ Tree root/index pages**! The buffer pool hit rate collapses to 0%.

### 2. CLOCK (Second-Chance Algorithm)
* **Rule:** A lightweight, lock-friendly approximation of LRU used by **PostgreSQL** (`clock-sweep`).
* **How It Works:**
  * Arrange all frames in a **circular buffer** with a rotating **clock hand** and a `ref_bit` (or usage count) per frame.
  * Whenever a page is accessed, set its `ref_bit = 1`.
  * When eviction is needed, sweep the clock hand:
    * If `pin_count > 0` $\implies$ skip it.
    * If `ref_bit == 1` $\implies$ give it a **second chance** (set `ref_bit = 0` and advance hand).
    * If `ref_bit == 0` $\implies$ **Evict this frame!**
* **Pro:** Avoids global linked-list lock contention on every single page read.

### 3. LRU-K *(Solves Sequential Flooding)*
* **Rule:** Track the timestamps of the **last $K$ accesses** (usually $K = 2$, called **LRU-2**) instead of just the last 1 access.
* **Why It Wins:** A one-off `Seq Scan` page only has 1 access (infinite backward $K$-distance), so it gets evicted immediately instead of kicking out frequently accessed index pages!

### 4. MRU (Most Recently Used) & Midpoint Insertion
* **MRU:** Evicts the *most* recently used page—ideal specifically during a `Seq Scan` that loops over a table larger than RAM.
* **Midpoint Insertion (MySQL InnoDB):** Splits the LRU list into a **New (Hot)** sublist (~63%) and an **Old (Cold)** sublist (~37%). Newly loaded pages enter at the **midpoint** (head of Old), and only move to New if accessed again after a short delay—completely neutralizing sequential flooding! *(Explored further in [[04 - InnoDB Storage Engine Internals]].)*

### Page Replacement Comparison

| Algorithm | Overhead | Resists Sequential Flooding? | Real-World Usage |
| :--- | :--- | :---: | :--- |
| **LRU** | Medium (list latch contention) | **No** | Classic textbook baseline |
| **CLOCK** | **Very Low** | Partially (with usage count) | **PostgreSQL** (Clock-Sweep) |
| **LRU-K** | Higher (tracks $K$ timestamps) | **Yes** | Enterprise / research engines |
| **Midpoint LRU** | Low–Medium | **Yes** | **MySQL InnoDB** |

---

## Quick-Reference Cheat Sheet

| Concept | Core Takeaway |
| :--- | :--- |
| **Buffer Pool** | Pre-allocated RAM divided into fixed-size **Frames** (= 1 DB page each). |
| **Page Table** | $O(1)$ hash map translating `Page_ID` $\rightarrow$ `Frame_ID`. |
| **Pin Count** | Tracks active users of a frame; `pin_count > 0` **blocks eviction**. |
| **Dirty Flag** | `TRUE` if modified in RAM; must be **flushed to disk** before eviction. |
| **Sequential Flooding** | A large `Seq Scan` wipes out hot cached pages under standard LRU. |
| **CLOCK / Midpoint LRU** | Production eviction policies that avoid LRU lock contention and scan pollution. |

---

**Previous Chapter:** [[01 - On-Disk Storage & Page Layout]]
**Next Chapter:** [[03 - Logging & Crash Recovery]] *(Write-Ahead Logging, Undo/Redo Logs, Checkpoints, and ARIES Crash Recovery).*

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[04 - Execution Plans & Performance Trade-offs]] — How over-indexing creates Buffer Pool RAM pressure
- [[04 - Physical Execution, Join Algorithms & Performance Tuning]] — Buffer frames in Block Nested Loop & Hash Joins
- [[03 - Redis Internals & Distributed Architecture]] — Comparing DB Buffer Pool eviction with Redis maxmemory eviction
<!-- DBMS-LINKS-END -->
