# Index Fundamentals & Classification

> [!abstract] Chapter Goal
> Understand what database indexes are, why they dramatically reduce disk I/O, and how traditional index files are classified by ordering, clustering, density, and levels—setting the stage for B+ Trees in [[02 - Index Data Structures]].

---

## 1. What is an Index?

A **database index** is an auxiliary, on-disk data structure that maps **search-key values** to the physical locations (disk block / row pointers) of the corresponding records in a table.

Think of it like the **index at the back of a textbook**: instead of flipping through all 800 pages to find "Normalization," you jump straight to the index, find the page number, and open that exact page.

### Structure of an Index Entry
Every index entry is a simple pair:

$$\langle \text{Search Key},\; \text{Pointer} \rangle$$

* **Search Key:** The attribute (or set of attributes) used to look up records. *(Note: A search key does NOT have to be a primary key or even unique.)*
* **Pointer:** Either a **block pointer** (address of a disk page) or a **record pointer** (block address + slot/offset inside the page, often called a `RID` or `TID`).

---

## 2. Why Databases Need Indexes

Database tables live on **secondary storage (SSD/HDD)** organized into fixed-size **blocks (pages)** (typically $4\text{ KB}$ to $16\text{ KB}$). Disk I/O is orders of magnitude slower than RAM access, so the main goal of indexing is to **minimize the number of disk block reads**.

### The Math Behind the Speedup
Suppose a table has $B = 100{,}000$ disk blocks:
* **Without an index (Full Table Scan):** You may have to read all $100{,}000$ blocks — time complexity $O(B)$.
* **With a sorted/tree index:** You narrow down the search logarithmically — time complexity $O(\log_f B)$, where $f$ is the fan-out (entries per index block). Reading **3 to 4 blocks** instead of $100{,}000$ is a massive speedup.

### What Indexes Accelerate
1. **Point Queries:** `WHERE user_id = 42`
2. **Range Queries:** `WHERE created_at BETWEEN '2026-01-01' AND '2026-01-31'`
3. **Sorting & Grouping:** `ORDER BY` and `GROUP BY` (when the index is already sorted)
4. **Joins:** Fast lookups on foreign keys during `JOIN` operations
5. **Uniqueness Enforcement:** Quickly checking if a value already exists on `INSERT`

---

## 3. Primary and Secondary Indexes

In classic DBMS theory (physical file organization), indexes are classified based on whether the **data file itself is physically ordered** on the search key.

### Primary Index
* Built on a **physically ordered** data file, where the ordering field is a **key field** (unique values, typically the Primary Key).
* **One entry per disk block** (not per record): stores the **first (anchor) key value** of each block and a pointer to that block.
* Because there is only 1 entry per block, a primary index is always **sparse** and very small.
* A table can have **at most one** primary index (a file can only be physically sorted in one way).

### Secondary Index
* Built on any **non-ordering field** (either a candidate key or a non-key attribute like `email` or `city`).
* Because the data file is **not** physically sorted by this field, matching records can be scattered across *any* disk block.
* Therefore, a secondary index must have **one entry for every record**—it is always **dense**.
* A table can have **many** secondary indexes.

| Feature | Primary Index | Secondary Index |
| :--- | :--- | :--- |
| **Data File Ordering** | Physically ordered on search key | **Not** ordered on search key |
| **Search Key Uniqueness** | Unique (key field) | Unique or non-unique |
| **Density** | **Sparse** (1 entry per block) | **Dense** (1 entry per record) |
| **Max per Table** | **1** | **Many** |

---

## 4. Clustered and Non-Clustered Indexes

In modern relational databases (MySQL InnoDB, SQL Server, PostgreSQL), the industry-standard terms are **Clustered** and **Non-Clustered** indexes.

### Clustered Index
* **Determines the physical storage order** of the actual table rows on disk.
* The leaf level of a clustered index **contains the actual data pages** (rows).
* **Limit:** Only **one** clustered index per table (rows can only be physically sorted in one order).
* **Best for:** Range queries (`BETWEEN`, `>`, `<`) and `ORDER BY`, because matching rows sit **contiguously** on disk (sequential I/O).

> [!note] Textbook Nuance: "Clustering Index" vs. "Clustered Index"
> * In classic textbooks (Elmasri/Navathe), a **Clustering Index** specifically means an index on a physically ordered **non-key** (duplicate-allowed) field, with 1 entry per distinct value.
> * In modern SQL engines (InnoDB, SQL Server), **Clustered Index** simply means the index whose leaf nodes *are* the table rows (usually built on the Primary Key).

### Non-Clustered Index
* Stored as a **separate structure** from the table's data pages.
* Leaf nodes store the indexed column value plus a **pointer** to the actual row:
  * In **PostgreSQL / Heap tables:** pointer is a physical Row ID (`CTID` / `RID`).
  * In **MySQL InnoDB:** pointer is the **Primary Key value** (requiring a second lookup into the clustered index, called a **key lookup** or **bookmark lookup**).
* **Limit:** A table can have **many** non-clustered indexes.

| Feature | Clustered Index | Non-Clustered Index |
| :--- | :--- | :--- |
| **Physical Row Order** | Dictates physical row order | Independent of physical row order |
| **Leaf Nodes Store** | Actual data rows | Key value + pointer (RID or PK) |
| **Max per Table** | **1** | **Many** |
| **Lookup Cost** | Direct (1 traversal) | Extra hop to fetch full row *(unless covering)* |

---

## 5. Dense and Sparse Indexes

Density describes **how many index entries exist** relative to the number of records in the data file.

### Dense Index
* Contains an index entry for **every search-key value** (or every record) in the data file.
* **Pros:** Can answer existence checks (`Does key K exist?`) without touching the data file; required for **secondary (non-clustered)** indexes.
* **Cons:** Larger index size $\implies$ more disk blocks to store and maintain on writes.

### Sparse Index
* Contains index entries for **only some** search-key values—typically **one entry per disk block** (the smallest key in that block).
* **Requirement:** The data file **must be physically sorted** on the search key.
* **How lookup works:** Find the largest index key $\le K$, follow its pointer to that block, and scan sequentially inside that single block.
* **Pros:** Much smaller index size, fewer disk reads to search the index, lower maintenance cost.

> [!example] Dense vs. Sparse Lookup Comparison
> Suppose a sorted table has 4 records per block:
> * **Block 1:** `10, 15, 20, 25`
> * **Block 2:** `30, 35, 40, 45`
>
> | Index Type | Index Entries Stored | Finding `K = 20` |
> | :--- | :--- | :--- |
> | **Dense** | `10, 15, 20, 25, 30, 35, 40, 45` (8 entries) | Jump directly to `20` $\rightarrow$ follow pointer. |
> | **Sparse** | `10` ($\rightarrow$ Block 1), `30` ($\rightarrow$ Block 2) (2 entries) | Largest key $\le 20$ is `10` $\rightarrow$ load Block 1 $\rightarrow$ scan in RAM for `20`. |

---

## 6. Single-Level and Multi-Level Indexing

### Single-Level Index
* A flat, ordered array of $\langle \text{Key}, \text{Pointer} \rangle$ pairs stored on disk.
* If the index itself spans $b_i$ disk blocks, searching it via **binary search** takes:
  $$\lceil \log_2(b_i) \rceil \text{ disk reads}$$
* **Problem:** For huge tables, even a single-level index can grow to thousands of blocks (e.g., $b_i = 16{,}384$ blocks $\implies \log_2(16{,}384) = 14$ disk reads just to search the index!).

### Multi-Level Index
* **Core Idea:** Treat the **first-level index** itself as a sorted file on disk, and build a **sparse index on top of it** (the 2nd level). Repeat until the top level fits inside **a single disk block** (the root).
* Let **blocking factor (fan-out)** $fo$ be the number of index entries that fit in one disk block.
  * Level 1 has $b_1$ blocks.
  * Level 2 has $\lceil b_1 / fo \rceil$ blocks.
  * Level 3 has $\lceil b_1 / fo^2 \rceil$ blocks.
* **Number of levels (disk reads):**
  $$t = \lceil \log_{fo}(b_1) \rceil + 1$$

> [!example] Why Multi-Level Indexing Wins
> Suppose a first-level index has $b_1 = 10{,}000$ blocks, and each index block holds $fo = 100$ entries:
> * **Single-Level (Binary Search):** $\lceil \log_2(10{,}000) \rceil = \mathbf{14}$ disk reads.
> * **Multi-Level Index:**
>   * Level 1: $10{,}000$ blocks
>   * Level 2: $10{,}000 / 100 = 100$ blocks
>   * Level 3 (Root): $100 / 100 = 1$ block
>   * Total index reads = **3 disk reads** (+ 1 read for the data block = **4 reads total**).

> [!tip] Bridge to Chapter 2: The Static Problem
> A basic multi-level index is **static**: as rows are inserted and deleted, blocks overflow or become empty, breaking the sorted order and requiring expensive full rebuilds.
> **Dynamic multi-level indexes**—specifically **B-Trees and B+ Trees**—solve this automatically by splitting and merging nodes on the fly.

---

## Quick-Reference Cheat Sheet

| Concept | Core Rule / Fact |
| :--- | :--- |
| **Index Entry** | $\langle \text{Search Key}, \text{Pointer} \rangle$ |
| **Primary Index** | Ordered key field $\implies$ always **sparse** (max 1 per table) |
| **Secondary Index** | Unordered field $\implies$ always **dense** (many per table) |
| **Clustered Index** | Leaf nodes **are** the sorted data rows (max 1 per table) |
| **Non-Clustered Index** | Separate structure pointing to rows via RID or PK (many per table) |
| **Single-Level Cost** | $\lceil \log_2(b_i) \rceil$ disk reads |
| **Multi-Level Cost** | $\lceil \log_{fo}(b_1) \rceil + 1$ disk reads (high fan-out $fo$ = shallow tree) |

---

**Next Chapter:** [[02 - Index Data Structures]] *(B-Tree, B+ Tree, internal splits/merges, and Hash Indexing).*

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[04 - Keys in DBMS]] — Primary keys vs. secondary search keys
- [[03 - Database System Structure and Architecture]] — Indexes as physical/internal-level structures
- [[01 - On-Disk Storage & Page Layout]] — Fixed-size disk blocks, pages & RIDs
- [[04 - InnoDB Storage Engine Internals]] — InnoDB clustered B+ Tree primary key storage
<!-- DBMS-LINKS-END -->
