# Inodes, File System Implementation & Journaling

> [!abstract] Chapter Overview
> How does an Operating System actually build a reliable file system on top of raw disk blocks? This final chapter of Unit 9 looks under the hood at **Layered File System Implementation**, the **UNIX Inode architecture** (with a worked max-file-size calculation), and how **Journaling File Systems** use Write-Ahead Logging to survive sudden power failures without corrupting your disk.

**Previous Chapter:** [[03 - File Allocation Methods & Free Space Management]]

---

## 1. File System Implementation

### 1.1 Layered File System Architecture
To manage complexity, file systems are designed as a stack of modular layers, where each layer uses the features of the layer directly beneath it:

```mermaid
flowchart TB
    L1[Application Programs] --> L2[Logical File System<br/><i>Manages metadata, directory structure, FCBs/Inodes & protection</i>]
    L2 --> L3[File-Organization Module<br/><i>Translates logical block # → physical block # & manages free space</i>]
    L3 --> L4[Basic File System<br/><i>Issues generic read/write commands to device drivers & manages buffers/caches</i>]
    L4 --> L5[I/O Control<br/><i>Device drivers & interrupt handlers translating commands to hardware signals</i>]
    L5 --> L6[Physical Devices<br/><i>HDD / SSD / NVMe</i>]
```

### 1.2 On-Disk vs. In-Memory Structures

| On-Disk Structures (Persistent) | In-Memory Structures (Volatile, in RAM) |
| :--- | :--- |
| **Boot Control Block (Boot Block):** Info needed to boot an OS from that volume (typically block 0). | **Mount Table:** Information about each currently mounted volume. |
| **Volume Control Block (Superblock):** Volume details—total blocks, free blocks, block size, free FCB/Inode counts. | **Directory-Structure Cache:** Holds recently accessed directory info for fast path lookups. |
| **Directory Structure:** Maps file names to Inode numbers / FCBs. | **System-Wide Open-File Table:** Contains a copy of the FCB/Inode for every currently open file (plus open count). |
| **File Control Block (FCB / Inode):** Stores all metadata for a single file (permissions, owner, size, timestamps, data block pointers). | **Per-Process Open-File Table:** Points to the system-wide table and tracks the process's current file-position pointer and access mode. |

---

## 2. Inodes (Index Nodes)

In UNIX/Linux file systems (`ext2`, `ext3`, `ext4`), a file's **File Control Block (FCB)** is called an **Inode (Index Node)**.

> [!warning] Classic Exam Trick: What Is *NOT* Stored in an Inode?
> An Inode stores **almost all** file metadata—owner (UID/GID), permissions (`rwx`), file size, timestamps, link count, and pointers to data blocks.
> **It does NOT store the File Name!**
> * *Why?* File names are stored in **Directory Entries** (`Filename → Inode Number`). Separating names from Inodes is what makes **Hard Links** possible (multiple names pointing to the same Inode).

### Combined Indexed Allocation (UNIX Inode Layout)
To support both **tiny files** (fast access, zero extra index blocks) and **massive files** (gigabytes/terabytes), a classic UNIX Inode uses a **Combined Scheme** with **15 block pointers**:
1. **12 Direct Pointers:** Point directly to the first $12$ data blocks of the file. *(Small files $\le 48\text{ KB}$ need zero extra index lookups!)*
2. **1 Single-Indirect Pointer:** Points to an **Index Block** full of pointers to data blocks.
3. **1 Double-Indirect Pointer:** Points to an Index Block of pointers $\to$ to **second-level Index Blocks** $\to$ to data blocks.
4. **1 Triple-Indirect Pointer:** Points to a **3-level tree** of Index Blocks $\to$ to data blocks.

```mermaid
flowchart LR
    subgraph INODE [Inode Structure]
        META[Metadata: Size, Owner, rwx, Timestamps]
        D[12 Direct Pointers]
        SI[1 Single-Indirect]
        DI[1 Double-Indirect]
        TI[1 Triple-Indirect]
    end

    D --> DB1[Data Blocks]
    SI --> IB1[Index Block] --> DB2[Data Blocks]
    DI --> IB2A[L1 Index] --> IB2B[L2 Index] --> DB3[Data Blocks]
    TI --> IB3A[L1] --> IB3B[L2] --> IB3C[L3] --> DB4[Data Blocks]
```

> [!example] Worked Exam Calculation: Maximum File Size
> Suppose a UNIX file system has:
> * **Block Size** $= 4\text{ KB} = 2^{12}\text{ bytes}$
> * **Block Pointer Size** $= 4\text{ bytes} = 2^2\text{ bytes}$
> * **Pointers per Index Block ($P$)** $= \frac{4\text{ KB}}{4\text{ bytes}} = \frac{2^{12}}{2^2} = 2^{10} = \mathbf{1024\text{ pointers}}$
>
> Maximum data addressable by each level:
> * **12 Direct Pointers:** $12 \times 4\text{ KB} = 48\text{ KB}$
> * **1 Single-Indirect:** $2^{10} \times 4\text{ KB} = 2^{22}\text{ bytes} = 4\text{ MB}$
> * **1 Double-Indirect:** $(2^{10})^2 \times 4\text{ KB} = 2^{32}\text{ bytes} = 4\text{ GB}$
> * **1 Triple-Indirect:** $(2^{10})^3 \times 4\text{ KB} = 2^{42}\text{ bytes} = \mathbf{4\text{ TB}}$
>
> **Total Maximum File Size:** $48\text{ KB} + 4\text{ MB} + 4\text{ GB} + 4\text{ TB} \approx \mathbf{4.004\text{ TB}}$.

---

## 3. Journaling File Systems

### The Crash-Consistency Problem
A single user operation (like creating a file or appending data) requires updating **multiple separate disk structures**:
1. Mark a new data block as "used" in the **Free-Space Bitmap**.
2. Add the block pointer to the file's **Inode**.
3. Write the actual **Data** to the block.

If a **power failure or OS crash** happens halfway through (e.g., after Step 1, before Step 2), the file system is left in an **inconsistent/corrupted state** (a "leaked" block marked used in the bitmap but belonging to no file!).
* **Old Solution (`fsck` / `chkdsk`):** On reboot, scan the *entire* disk to find and repair inconsistencies. On modern multi-terabyte drives, a full `fsck` can take **hours**.

### How Journaling (Write-Ahead Logging) Solves This
A **Journaling File System** (borrowed from database **Write-Ahead Logging (WAL)**) reserves a dedicated circular area on disk called the **Journal (Log)**. Before modifying the actual file system structures, all changes are recorded as an atomic **Transaction**:

```mermaid
flowchart LR
    S1[1. Write Transaction<br/>to Journal] --> S2[2. Write Commit Record<br/>to Journal]
    S2 --> S3[3. Checkpoint: Apply changes<br/>to actual Disk locations]
    S3 --> S4[4. Clear Transaction<br/>from Journal]
```

1. **Log:** Write all intended metadata/data updates sequentially to the **Journal**.
2. **Commit:** Once all updates are safely in the Journal, write a **Commit Record** (the operation is now considered safely completed).
3. **Checkpoint:** In the background, copy the changes from the Journal to their actual permanent locations on disk.
4. **Free:** Once checkpointing finishes, remove the transaction from the Journal.

### Crash Recovery (Instant!)
If the system crashes and reboots, the OS **only scans the small Journal** (takes milliseconds instead of hours!):
* **Committed Transactions** (have a Commit Record): **Replay (Redo)** them to disk to ensure they are completely applied.
* **Uncommitted Transactions** (crash happened before Commit): **Ignore / Discard** them—the actual file system was never touched, so it remains 100% consistent!

### Journaling Modes
* **Metadata Journaling (e.g., `ext4` ordered mode, `NTFS`, `XFS`):** Only logs **metadata** changes (Inodes, Bitmaps, Directories). *Fast, prevents structural corruption, though file contents written right at crash time might be stale.*
* **Full Data Journaling:** Logs **both metadata AND file data** to the Journal. *Safest, but slower because every byte of data is written to disk twice (once to the Journal, once to the file).*

---

## 4. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **Why is the file name stored in the Directory Entry rather than inside the Inode?**
>    * *Answer:* Storing the name in the Directory Entry (`Name → Inode #`) decouples a file's identity from its name, allowing **multiple Hard Links** (different names in different directories) to point to the exact same Inode.
> 2. **In a Journaling File System, what happens on reboot if a crash occurs *after* a transaction's Commit Record is written, but *before* Checkpointing completes?**
>    * *Answer:* During recovery, the OS sees the Commit Record in the Journal and **replays (redoes)** the transaction to its final disk locations, guaranteeing no committed work is lost.
> 3. **Why is Metadata Journaling much more common as a default than Full Data Journaling?**
>    * *Answer:* Full Data Journaling requires writing all file data **twice** (once to the journal and once to its final disk block), cutting write throughput roughly in half. Metadata Journaling protects the file system structure from corruption with minimal performance overhead.

---
