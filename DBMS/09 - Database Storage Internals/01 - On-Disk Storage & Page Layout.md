# On-Disk Storage & Page Layout

> [!abstract] Chapter Goal
> Zoom in from high-level database files down to the exact byte layout of a single row on disk—understanding **Pages**, **Heap Files**, **Slotted Pages**, and **Record Structures**—before moving into RAM caching in [[02 - Buffer Management & Memory Caching]].

> [!info] Running Example (Chapters 1–4)
> Throughout this unit, we will trace a single `UPDATE` on a `users` table:
> ```sql
> UPDATE users SET city = 'Lucknow' WHERE user_id = 101;
> ```
> In this chapter, we see how row `user_id = 101` is physically located inside a file, a page, a slot, and a byte-level record.

---

## 1. How Databases Store Data on Disk

A database is **not** a magical cloud of tables—at the operating system level, it is simply a collection of **binary files** stored on non-volatile storage (SSD/HDD).

### The Physical Storage Hierarchy
```text
Database Instance
  └── Tablespace / Data Directory
        └── Table File(s) (e.g., users.ibd or base/16384/16390)
              └── Pages / Blocks (Fixed-size chunks, e.g., 8 KB or 16 KB)
                    └── Rows / Records (Tuples)
                          └── Columns / Attributes (Raw Bytes)
```

### Why Databases Manage Their Own Storage Format
Instead of storing rows as plain CSV or JSON text files, DBMS engines design custom binary formats to:
1. **Minimize Disk I/O:** Read and write in fixed-size blocks aligned with hardware.
2. **Support Fast Random Access:** Jump directly to byte offset `Page_ID * Page_Size` in $O(1)$ time without scanning the whole file.
3. **Control Durability & Caching:** Explicitly control *when* dirty bytes hit disk (`fsync`) rather than trusting the OS page cache.

---

## 2. Database Pages and Blocks

A **Database Page** (often called a **Block**) is the **smallest unit of data** that a DBMS reads from or writes to disk. Even if you only want 1 column of 1 row (`city` for `user_id = 101`), the database must load the **entire page** containing that row into RAM.

### Typical Page Sizes
| Engine             | Default Page Size |
| :----------------- | :---------------: |
| **PostgreSQL**     |   $8\text{ KB}$   |
| **MySQL (InnoDB)** |  $16\text{ KB}$   |
| **SQL Server**     |   $8\text{ KB}$   |
| **Oracle**         |   $8\text{ KB}$   |
| **SQLite**         |   $4\text{ KB}$   |

### Hardware Block vs. OS Page vs. Database Page
* **Hardware Sector / Block:** $512\text{ B}$ or $4\text{ KB}$ (smallest unit the SSD/HDD hardware reads/writes).
* **OS Page:** Usually $4\text{ KB}$ (virtual memory unit).
* **Database Page:** A multiple of the OS/hardware page ($4\text{ KB}$–$16\text{ KB}$) so every DB page maps cleanly to disk sectors.
* Every page has a unique **`Page_ID`**, which the Storage Manager translates into a `(File_ID, Byte_Offset)` pair.

---

## 3. Heap Files

A **Heap File** is an **unordered collection of pages** where rows are stored wherever there is free space. *(Note: "Heap" here means "a pile of pages"—it has nothing to do with the binary heap data structure!)*

Because a table can span thousands of pages, the DBMS needs a fast way to find:
1. Which pages belong to the table, and
2. Which pages have **enough free space** for a new `INSERT`.

### Two Ways to Organize a Heap File

| Organization                        | How It Works                                                                                                        | Pros & Cons                                                                                                                             |
| :---------------------------------- | :------------------------------------------------------------------------------------------------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------- |
| **Linked List of Pages**            | Header page points to two doubly linked lists: **Full Pages** and **Free Pages**.                                   | Simple, but finding a page with enough free space for a *large* row requires scanning the free list sequentially.                       |
| **Page Directory (Free Space Map)** | Special directory pages store pairs of $\langle \text{Page\_ID},\; \text{Free\_Bytes} \rangle$ for every data page. | **Much faster!** One directory lookup immediately locates a page with enough free space for any `INSERT`. *(Used by PostgreSQL's FSM.)* |

---

## 4. Page Structure

Every database page is a self-contained binary structure starting with a **Page Header** followed by the **Data Area**.

### Common Fields in a Page Header
* **Page Size & Checksum:** Detects silent disk corruption (bit rot) when reading the page back.
* **LSN (Log Sequence Number):** The ID of the last WAL/Redo log record that modified this page *(crucial for crash recovery in [[03 - Logging & Crash Recovery]])*.
* **Free Space Pointers:** Byte offsets marking where free space begins and ends.
* **Slot Count / Record Count:** Number of tuples currently stored in the page.
* **Transaction / Visibility Metadata:** Engine-specific flags (e.g., all-visible flag in PostgreSQL).

---

## 5. Slotted Pages

If all rows were fixed-length, storing them in a page would be trivial. However, real tables have **variable-length columns** (`VARCHAR`, `TEXT`, `JSON`), and rows get updated and deleted constantly—leaving fragmented holes inside the page.

The **Slotted Page** is the universal industry-standard page layout that solves this cleanly.

### Anatomy of a Slotted Page

```text
┌───────────────────────────────────────────────────────────┐
│ Page Header (Page ID, LSN, Checksum, Free Space Pointers) │
├───────────────────────────────────────────────────────────┤
│ Slot Array (Grows Downward ▼)                             │
│  [Slot 0: offset=8120, len=72]                            │
│  [Slot 1: offset=8050, len=70]                            │
│  [Slot 2: EMPTY / DELETED]                                │
├───────────────────────────────────────────────────────────┤
│                                                           │
│                 FREE SPACE (Contiguous)                   │
│                                                           │
├───────────────────────────────────────────────────────────┤
│ Tuple Data (Grows Upward ▲)                               │
│  [Tuple 1 (70 bytes) at offset 8050]                      │
│  [Tuple 0 (72 bytes) at offset 8120]                      │
└───────────────────────────────────────────────────────────┘
```

### How It Works
1. **Slot Array (Top, grows downward):** Each slot stores the `(byte_offset, length)` pointing to a tuple inside the page.
2. **Tuple Data (Bottom, grows upward):** Actual row bytes are packed starting from the end of the page moving upward.
3. **Free Space (Middle):** The page is full when the Slot Array meets the Tuple Data.

### Why Slotted Pages Are Genius: Stable `RID`s!
Every row in the database is uniquely addressed by a **Record ID (`RID` / `CTID`)**:

$$\text{RID} = (\text{Page\_ID},\; \text{Slot\_Number})$$

* **Internal Compaction:** When rows are deleted or updated (like our `UPDATE users SET city = 'Lucknow'`), the DBMS can **shift tuples around inside the page** to reclaim fragmented free space—and simply update the `byte_offset` inside the Slot Array!
* **External Indexes Never Break:** Because secondary indexes in heap-based engines (like PostgreSQL) point to `(Page_ID, Slot_Number)`—not the raw byte offset—**compacting a page never requires updating a single index!** *(In MySQL InnoDB, secondary indexes point to the **Primary Key** instead of a physical RID.)*

---

## 6. Rows and Records (Tuple Layout)

Inside the bottom section of a slotted page, each **Row (Tuple)** is stored as a compact sequence of bytes.

### Anatomy of a Single Tuple

```text
┌───────────────────┬──────────────┬───────────────────────────┬──────────────────────────┐
│   Tuple Header    │ Null Bitmap  │  Fixed-Length Columns     │ Variable-Length Columns  │
│ (xmin/xmax, flags)│ (1 bit/col)  │ (INT, BIGINT, TIMESTAMP)  │ (offset/len + raw bytes) │
└───────────────────┴──────────────┴───────────────────────────┴──────────────────────────┘
```

1. **Tuple Header:**
   * Stores MVCC visibility metadata (e.g., `xmin`/`xmax` in PostgreSQL, or `DB_TRX_ID` + `DB_ROLL_PTR` in InnoDB) and tuple flags.
2. **Null Bitmap:**
   * A compact bit array (1 bit per column) marking `NULL` columns so they take **0 bytes** in the data area *(polarity varies by engine: `1 = NULL` in MySQL InnoDB vs. `0 = NULL` in PostgreSQL)*.
3. **Fixed-Length Attributes:**
   * Stored directly in order (`INT` = 4 bytes, `BIGINT` = 8 bytes). Their byte position is known immediately from the schema.
4. **Variable-Length Attributes (`VARCHAR`, `TEXT`):**
   * Stored with a small **length prefix** (or offset pointer) followed by the actual UTF-8 bytes.

> [!tip] What If a Row Is Bigger Than a Page? (Overflow / TOAST Pages)
> A standard tuple cannot span across two regular pages. If a `TEXT` or `BLOB` column is huge (e.g., a $50\text{ KB}$ article inside an $8\text{ KB}$ page), the DBMS compresses it or moves the large value out to separate **Overflow Pages** (called **TOAST** in PostgreSQL or **Off-Page Storage** in InnoDB), leaving only a tiny **pointer** inside the main tuple!

---

## Quick-Reference Cheat Sheet

| Concept                    | Core Takeaway                                                                               |
| :------------------------- | :------------------------------------------------------------------------------------------ |
| **Database Page**          | Smallest unit of Disk I/O ($8\text{ KB}$ PostgreSQL, $16\text{ KB}$ InnoDB).                |
| **Heap File**              | Unordered collection of pages tracked via a Linked List or **Page Directory (FSM)**.        |
| **Slotted Page**           | Slot array grows **down**, tuple data grows **up**, free space in the **middle**.           |
| **RID (`Page_ID, Slot#`)** | Keeps index pointers valid even when tuples shift during page compaction.                   |
| **Tuple Layout**           | Header (MVCC) + Null Bitmap + Fixed-length cols + Variable-length cols.                     |
| **Overflow / TOAST**       | Stores oversized `TEXT`/`BLOB` values on separate pages, leaving a pointer in the main row. |

---

**Next Chapter:** [[02 - Buffer Management & Memory Caching]] *(how pages are loaded into the Buffer Pool, pinned, marked dirty, and evicted via Page Replacement Algorithms).*

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[03 - Database System Structure and Architecture]] — Internal (Physical) schema level
- [[01 - Index Fundamentals & Classification]] — Disk blocks, RIDs & clustered vs. non-clustered pointers
- [[02 - Index Data Structures]] — B+ Tree nodes mapped 1-to-1 to fixed-size pages
- [[03 - Partitioning & Sharding]] — Why vertical partitioning packs more hot rows per page
<!-- DBMS-LINKS-END -->
