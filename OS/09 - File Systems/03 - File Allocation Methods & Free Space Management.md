# File Allocation Methods & Free Space Management

> [!abstract] Chapter Overview
> A disk is divided into thousands or millions of fixed-size **disk blocks** (typically $4\text{ KB}$). The File System must decide **how to allocate these blocks to files** so that disk space is utilized efficiently and files can be accessed quickly. It must also track which blocks are currently free. This chapter covers the **3 File Allocation Methods** (**Contiguous**, **Linked**, and **Indexed**) and the **4 Free Space Management Techniques**.

**Previous Chapter:** [[02 - Directory Structures, Mounting, Sharing & Protection]]

---

## 1. File Allocation Methods

### 1.1 Contiguous Allocation
* **How It Works:** Each file occupies a set of **contiguous (adjacent) blocks** on the disk.
* **Directory Entry:** Only needs to store two values: the **Starting Block Address ($b$)** and the **Length ($n$ blocks)**.
* **Block Calculation:** To access the $i$-th block of a file, the OS simply jumps to block $b + i$.

```mermaid
flowchart LR
    DIR["Directory Entry<br/>file.txt: Start=2, Len=4"] --> B2[Block 2]
    B2 --> B3[Block 3] --> B4[Block 4] --> B5[Block 5]
```

* **Pros:**
  * **Fastest Sequential Access:** Minimal disk head movement (blocks are physically adjacent).
  * **Instant Direct (Random) Access:** $O(1)$ calculation ($b + i$).
* **Cons:**
  * **External Fragmentation:** As files are created and deleted, free space breaks into scattered holes (requiring expensive **compaction**).
  * **File Growth Problem:** If a file needs to grow beyond its allocated length and the adjacent block is already occupied, the *entire file* must be copied to a larger free hole.
* *Real-World Use:* Write-once media like **CD-ROMs / DVDs**, where file sizes are known in advance and never change.

---

### 1.2 Linked Allocation
* **How It Works:** Each file is a **linked list of disk blocks**—blocks can be **scattered anywhere** on the disk.
* **Directory Entry:** Stores a pointer to the **First Block** (and optionally the **Last Block**) of the file.
* **Block Structure:** Each disk block reserves a few bytes (e.g., $4$ bytes) for a **pointer to the next block** (the last block contains `NULL` / `-1`).

```mermaid
flowchart LR
    DIR["Directory Entry<br/>file.txt: Start=9, End=25"] --> B9["Block 9 | → 16"]
    B9 --> B16["Block 16 | → 1"]
    B16 --> B1["Block 1 | → 25"]
    B1 --> B25["Block 25 | NULL"]
```

* **Pros:**
  * **Zero External Fragmentation:** Any free block anywhere on disk can be allocated to any file.
  * **Dynamic Growth:** A file can grow effortlessly—just link a new free block to the end.
* **Cons:**
  * **No Direct (Random) Access:** To reach the $i$-th block, the OS must **traverse the chain from the beginning** ($O(i)$ disk reads!).
  * **Pointer Overhead:** Every block loses a few bytes to store the next-block pointer.
  * **Poor Reliability:** If a single pointer is corrupted, the rest of the file is lost.

> [!info] Important Variant: FAT (File Allocation Table)
> Used by MS-DOS and USB drives (**FAT32 / exFAT**). Instead of storing pointers *inside* the data blocks, **all next-block pointers are pulled out into a single centralized table (the FAT)** stored at the beginning of the disk partition (and cached in RAM).
> * **Benefit:** Random access becomes **much faster**, because traversing the linked chain happens entirely in RAM (inside the FAT) rather than doing slow disk reads!

---

### 1.3 Indexed Allocation
* **How It Works:** Solves the direct-access problem of Linked Allocation by bringing **all block pointers for a file together into one dedicated block** called the **Index Block**.
* **Directory Entry:** Stores the address of the file's **Index Block**.
* **Access:** The $i$-th entry in the Index Block points directly to the $i$-th data block of the file.

```mermaid
flowchart LR
    DIR["Directory Entry<br/>file.txt: Index Block = 19"] --> IDX["Index Block 19<br/>[0] → 9<br/>[1] → 16<br/>[2] → 1<br/>[3] → 25"]
    IDX --> B9[Block 9]
    IDX --> B16[Block 16]
    IDX --> B1[Block 1]
    IDX --> B25[Block 25]
```

* **Pros:**
  * **Fast Direct (Random) Access** ($O(1)$ lookup in the Index Block).
  * **Zero External Fragmentation** and easy dynamic file growth.
* **Cons:**
  * **Index Block Overhead:** Even a tiny 10-byte file wastes an entire $4\text{ KB}$ disk block just for its Index Block.
  * **Max File Size Limit:** A single Index Block can only hold a fixed number of pointers (e.g., $\frac{4\text{ KB}}{4\text{ bytes}} = 1024$ pointers $\implies 4\text{ MB}$ max file size).
* **Scaling to Large Files:**
  * **Linked Scheme:** Chain multiple index blocks together.
  * **Multilevel Index:** A first-level index block points to second-level index blocks (just like multilevel paging).
  * **Combined Scheme (UNIX Inode):** Mixes direct pointers with single-, double-, and triple-indirect pointers (covered in detail in [[04 - Inodes, File System Implementation & Journaling|Chapter 4]]).

---

## 2. Master Comparison: File Allocation Methods

| Feature | Contiguous | Linked (Standard) | Linked (FAT) | Indexed |
| :--- | :---: | :---: | :---: | :---: |
| **External Fragmentation** | **Yes** | **No** | **No** | **No** |
| **Sequential Access** | **Fastest** | Fast | Fast | Fast |
| **Direct (Random) Access** | **Fastest** ($O(1)$) | **Very Slow** ($O(n)$) | Moderate (RAM lookup) | **Fast** ($O(1)$) |
| **Dynamic File Growth** | **Difficult** | Easy | Easy | Easy |
| **Metadata Overhead** | Minimal (Start + Len) | Pointer in every block | Centralized FAT table | Dedicated Index Block(s) |
| **Best Use Case** | Read-only media (CD/DVD) | Sequential-only files | USB drives (FAT32) | General-purpose OSes (ext4, NTFS) |

---

## 3. Free Space Management

Since disk space is finite, the OS must maintain a **Free-Space List** recording all unallocated disk blocks so it can quickly reuse space freed by deleted files. There are **four standard implementations**:

### 3.1 Bit Vector (Bitmap)
* Each disk block is represented by **1 bit**:
  * **`1`** = Free block *(or `0` depending on OS convention)*
  * **`0`** = Allocated block
* *Example:* If blocks `2, 3, 4, 5, 8, 9` are free, the bitmap begins with: `0011110011...`
* **Pros:** Very simple; modern CPUs have hardware bit-manipulation instructions to find the first free block (or $n$ contiguous free blocks) extremely fast.
* **Cons:** Requires extra space in RAM to be efficient (e.g., a $1\text{ TB}$ disk with $4\text{ KB}$ blocks needs $32\text{ MB}$ for its bitmap).

### 3.2 Linked List (Free List)
* Link all free disk blocks together into a **linked list**, keeping a pointer to the **first free block** in a special disk location (and cached in RAM).
* **Pros:** **Zero wasted space** (pointers are stored inside the free blocks themselves).
* **Cons:** **Very inefficient to traverse**—finding $n$ contiguous free blocks requires reading multiple blocks from disk.

### 3.3 Grouping
* A modification of the Linked List approach:
  * Store the addresses of **$n$ free blocks** inside the **first free block**.
  * The first $n - 1$ addresses point to actual free blocks; the **$n$-th address** points to another block containing the addresses of the next $n$ free blocks.
* **Pros:** Allows the OS to find a **large number of free blocks quickly** in a single disk read (unlike the standard Linked List).

### 3.4 Counting
* Takes advantage of the fact that **several contiguous blocks are often allocated or freed simultaneously** (especially in contiguous allocation).
* Instead of listing every individual free block, each entry stores a pair: **`(Starting Free Block Address, Count of Contiguous Free Blocks)`**.
* **Pros:** Keeps the overall free-space list **much shorter** when free space is mostly contiguous.

---

## 4. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **Why does standard Linked Allocation perform poorly for Direct (Random) Access, and how does FAT improve it?**
>    * *Answer:* In standard Linked Allocation, pointers are scattered inside data blocks on disk, so reaching block $k$ requires $k$ slow disk reads. **FAT** centralizes all pointers into a single table cached in RAM, allowing the OS to follow the chain in memory and perform only **1 disk read** for the target block.
> 2. **How much space does a Bit Vector (Bitmap) require for a $16\text{ GB}$ disk with a $4\text{ KB}$ block size?**
>    * *Answer:* Number of blocks $= \frac{16\text{ GB}}{4\text{ KB}} = \frac{2^{34}}{2^{12}} = 2^{22}$ blocks. At $1\text{ bit}$ per block, that is $2^{22}\text{ bits} = \frac{2^{22}}{8}\text{ bytes} = 2^{19}\text{ bytes} = \mathbf{512\text{ KB}}$.
> 3. **Why is Indexed Allocation preferred over Contiguous Allocation in modern general-purpose file systems?**
>    * *Answer:* Indexed Allocation completely eliminates **External Fragmentation** and supports seamless **dynamic file growth**, while still providing fast $O(1)$ **Direct (Random) Access**.

---

**Next Chapter:** [[04 - Inodes, File System Implementation & Journaling]]