# Index Data Structures

> [!abstract] Chapter Goal
> Understand the core data structures that power real-world database indexes—comparing **B-Trees**, **B+ Trees** (and how they split, merge, and stay balanced on disk), and **Hash Indexes**.

---

## 1. B-Tree (Balanced Tree)

A **B-Tree** is a self-balancing, multi-way search tree designed specifically for **disk-based storage** (where reading a single disk block is expensive, so each node is sized to match one full disk page).

### Key Properties of a B-Tree of Order $m$
* **Balanced:** Every leaf node is at the **exact same depth** from the root.
* **High Fan-Out:** Each node holds many keys (often hundreds), keeping the tree very **short** (typically 3–4 levels even for millions of rows).
* **Node Capacity (Order $m$):**
  * **Root:** Between $1$ and $m - 1$ keys (and $2$ to $m$ children, if not a leaf).
  * **Internal & Leaf Nodes:** Between $\lceil m/2 \rceil - 1$ and $m - 1$ keys.
* **Data Pointers Everywhere:** In a standard B-Tree, **both internal nodes and leaf nodes** store keys *and* record pointers (or actual data).

### Pros & Cons of Standard B-Trees
* **Pro:** A search can terminate early if the key is found in an internal node (near the root).
* **Con (Lower Fan-Out):** Storing data pointers inside internal nodes wastes precious page space, reducing the number of keys per block and making the tree **taller** (more disk I/O).
* **Con (Slow Range Queries):** Scanning `WHERE id BETWEEN 10 AND 50` requires bouncing up and down the tree (in-order traversal) with random disk reads.

---

## 2. B+ Tree

The **B+ Tree** is an optimized variant of the B-Tree and is the **default index structure** in almost every major RDBMS (PostgreSQL, MySQL InnoDB, SQL Server, Oracle, SQLite).

### How a B+ Tree Improves on a B-Tree
1. **Internal Nodes Store ONLY Routing Keys:**
   * No record pointers or row data in internal nodes—only separator keys and child block pointers.
   * **Result:** Much higher **fan-out** $\implies$ shorter tree $\implies$ fewer disk reads!
2. **All Data Pointers Live in the Leaf Nodes:**
   * Every search always goes all the way down to a leaf node (predictable, uniform $O(\log_f N)$ lookup cost).
   * Keys in internal nodes are *copies* of leaf keys used purely as signposts.
3. **Leaf Nodes Form a Doubly Linked List:**
   * Every leaf page has pointers to its `prev` and `next` sibling leaves.
   * **Result:** Range queries (`BETWEEN`, `>`, `<`) and `ORDER BY` simply find the starting key once, then **scan sequentially** across linked leaf pages!

### B-Tree vs. B+ Tree Comparison

| Feature | B-Tree | B+ Tree |
| :--- | :--- | :--- |
| **Where Data/Record Pointers Live** | Both internal & leaf nodes | **Leaf nodes only** |
| **Internal Node Fan-Out** | Lower (space taken by data pointers) | **Higher** (keys + child pointers only) |
| **Tree Height** | Slightly taller | **Shorter** (fewer disk I/Os) |
| **Search Termination** | Can stop at any level | Always ends at a leaf node |
| **Range Queries (`BETWEEN`, `ORDER BY`)** | Slow (requires tree traversal) | **Very fast** (linked list scan of leaves) |
| **Duplicate Keys in Tree** | No (each key appears once) | Yes (routing keys in internal nodes repeat leaf keys) |

---

## 3. How B+ Trees Work Internally

Every node in a B+ Tree corresponds to **one disk page** (e.g., $8\text{ KB}$ in PostgreSQL, $16\text{ KB}$ in MySQL InnoDB).

### 1. Search (Point & Range)
* **Point Lookup (`WHERE id = 42`):**
  1. Start at the **Root** page (almost always cached in RAM).
  2. Binary search the sorted keys inside the node to pick the right child pointer.
  3. Follow the pointer down level by level until you reach the **Leaf** page.
  4. Binary search the leaf page to find `42` and its row pointer (or actual row, if clustered).
* **Range Lookup (`WHERE id BETWEEN 42 AND 100`):**
  1. Run a point lookup for `42` to land on the starting leaf page.
  2. Follow the `next` leaf pointers sequentially until you pass `100`.

### 2. Insertion & Page Splits
1. Locate the target **leaf page** where the new key belongs and insert it in sorted order.
2. **If the leaf has space:** Done!
3. **If the leaf overflows (Page Split):**
   * Allocate a new leaf page and move the **upper half** of the keys to the new page.
   * Link the new leaf into the doubly linked list.
   * **Copy up** the smallest key of the new leaf into the **parent** internal node as a new separator key.
   * If the parent overflows, split the parent too—except for internal nodes, you **push up** (move, don't copy) the middle key.
   * If the root splits, create a new root $\implies$ the tree grows **upward** by 1 level, keeping all leaves at the exact same depth.

> [!tip] Crucial Exam Distinction: Copy Up vs. Push Up
> * **Leaf Node Split:** **Copy up** the middle key (it must stay in the leaf *and* appear in the parent as a signpost).
> * **Internal Node Split:** **Push up** the middle key (it moves to the parent and is removed from the split internal node).

### 3. Deletion & Merging (Underflow)
1. Locate the key in the leaf page and delete it.
2. **If the leaf stays at least half full ($\ge 50\%$):** Done!
3. **If the leaf underflows ($< 50\%$ full):**
   * **Redistribute (Borrow):** Try to borrow a key from an adjacent sibling leaf and update the parent separator key.
   * **Merge (Coalesce):** If siblings are also at minimum capacity, merge the two leaves into one and delete the separator key from the parent.
   * *(Note: Many real databases skip aggressive merging and leave slightly underfull pages to avoid thrashing on future inserts.)*

> [!example] Why B+ Trees Stay So Shallow (Fan-Out Math)
> Suppose a disk page is $16\text{ KB}$, each key is $8\text{ bytes}$, and each child pointer is $8\text{ bytes}$ ($16\text{ bytes}$ per entry):
> * **Fan-out ($f$):** $16{,}384 / 16 \approx \mathbf{1{,}000}$ children per internal node.
> * **Level 1 (Root):** $1$ page $\rightarrow 1{,}000$ children.
> * **Level 2:** $1{,}000$ pages $\rightarrow 1{,}000{,}000$ children.
> * **Level 3 (Leaves):** $1{,}000{,}000$ pages $\rightarrow$ **hundreds of millions of rows** reachable in just **3 disk reads** for a clustered or covering index (add +1 hop for a non-clustered table lookup; and with root + level 2 cached in RAM, often just **1–2 disk reads**!).

---

## 4. Hash Indexing

A **Hash Index** uses a **hash function** $h(k)$ to map a search key $k$ directly to a **bucket** (disk address) containing the record pointer.

### How It Works
* **Lookup (`WHERE email = 'a@b.com'`):** Compute $b = h(\text{'a@b.com'})$, jump straight to bucket $b$, and fetch the pointer.
* **Time Complexity:** **$O(1)$** average case (constant time, independent of table size!).
* **Collisions:** When two different keys hash to the same bucket ($h(k_1) = h(k_2)$), the database resolves it using **overflow buckets (chaining)** or **dynamic hashing** (like Extendible Hashing or Linear Hashing).

### Strict Limitations of Hash Indexes
Because a hash function scrambles key order ($h(10)$ and $h(11)$ land in completely unrelated buckets), Hash Indexes **cannot** be used for:
* **Range Queries:** `WHERE age > 25` or `BETWEEN`
* **Sorting:** `ORDER BY`
* **Prefix / Pattern Matching:** `WHERE name LIKE 'Al%'`
* **Partial Composite Keys:** Must match *every* column in the hash key for equality (`=`).

### B+ Tree vs. Hash Index

| Feature | B+ Tree Index | Hash Index |
| :--- | :--- | :--- |
| **Equality Queries (`=`)** | $O(\log_f N)$ (very fast, 3–4 hops) | **$O(1)$** (fastest possible) |
| **Range Queries (`<`, `>`, `BETWEEN`)** | **Supported & Fast** | **Not Supported** |
| **Sorting (`ORDER BY`)** | **Supported** | **Not Supported** |
| **Prefix Matching (`LIKE 'abc%'`)** | **Supported** | **Not Supported** |
| **Default in RDBMS?** | **Yes** (general-purpose workhorse) | No (opt-in for pure equality workloads) |

---

## Quick-Reference Cheat Sheet

| Concept | Core Takeaway |
| :--- | :--- |
| **B-Tree** | Balanced disk tree; stores data pointers in *all* nodes (lower fan-out, poor range scans). |
| **B+ Tree** | Data pointers in **leaves only**; leaves linked in a **doubly linked list**; high fan-out, fast range scans. |
| **B+ Tree Split Rule** | Leaf split $\rightarrow$ **Copy up**; Internal split $\rightarrow$ **Push up**. |
| **Hash Index** | $O(1)$ for exact equality (`=`) only; useless for ranges, `ORDER BY`, or `LIKE`. |

---

**Previous Chapter:** [[01 - Index Fundamentals & Classification]]
**Next Chapter:** [[03 - Practical Index Design]] *(Unique, Composite, Leftmost Prefix Rule, Covering Indexes, and Selectivity/Cardinality).*

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[01 - On-Disk Storage & Page Layout]] — How each B+ Tree node maps to one disk page
- [[04 - InnoDB Storage Engine Internals]] — InnoDB 16KB B+ Tree pages & Adaptive Hash Index
- [[02 - Document & Search Engine Internals]] — WiredTiger B-Trees vs. Elasticsearch Inverted Indexes
- [[01 - NoSQL Foundations & Core Data Models]] — B+ Trees vs. LSM-Trees in write-heavy Wide-Column stores
<!-- DBMS-LINKS-END -->
