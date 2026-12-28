# Disk Management & RAID Levels

> [!abstract] Chapter Overview
> Before an Operating System can store a single file on a brand-new disk, the raw hardware must be prepared, partitioned, and made bootable. Furthermore, because individual disks inevitably fail, servers combine multiple drives into **RAID** arrays for speed and fault tolerance. This final chapter of Unit 11 covers **Disk Management** (formatting, booting, bad blocks, swap space) and all major **RAID Levels**.

**Previous Chapter:** [[03 - Disk Structure & Disk Scheduling Algorithms]]

---

## 1. Disk Management

### 1.1 Disk Formatting (Three Steps)
A brand-new magnetic disk is just a blank slate of magnetic platters. Preparing it for use requires **three steps**:
1. **Low-Level (Physical) Formatting:**
   * Usually done at the factory. Divides the disk into physical **sectors** that the disk controller can read and write.
   * Each sector consists of a **Header** (sector number), **Data Area** (typically $512\text{ B}$ or $4\text{ KB}$), and a **Trailer** containing an **Error-Correcting Code (ECC)** to detect and fix bit flips.
2. **Partitioning:**
   * Divides the physical disk into one or more logical groups of cylinders called **Partitions** (volumes). The OS treats each partition as a separate independent disk (e.g., `C:` and `D:` on Windows, or `/` and `/home` on Linux).
3. **Logical Formatting (Making a File System):**
   * Writes the initial **File System data structures** onto each partition—such as the Superblock, free-space bitmap, Inode tables, and an empty root directory (`ext4`, `NTFS`, `APFS`).

### 1.2 Boot Block (MBR vs. GPT)
When a computer powers on, it needs an initial program to load the OS kernel into RAM:
* A tiny, immutable **Bootstrap Loader** stored in motherboard **ROM / Firmware** (BIOS or UEFI) runs first.
* It reads the full bootstrap program from a fixed location on the disk called the **Boot Block** (on a bootable **Boot Disk**), which then loads the OS kernel.

| Feature | MBR (Master Boot Record) | GPT (GUID Partition Table) |
| :--- | :--- | :--- |
| **Firmware** | Legacy **BIOS** | Modern **UEFI** |
| **Max Disk Size** | **$2\text{ TB}$** (32-bit LBA) | **$9.4\text{ ZB}$** (64-bit LBA) |
| **Max Partitions** | $4$ primary partitions | $128+$ partitions (standard) |
| **Reliability** | Single copy at Sector 0 (vulnerable) | **Redundant backup header** at the end of the disk + CRC32 checksums |

### 1.3 Bad-Block Management
Disks have moving parts and microscopic tolerances, so sectors occasionally go bad (become unreadable). Modern disk controllers handle bad blocks automatically using **two techniques**:
* **Sector Sparing (Forwarding):** The controller maintains a pool of hidden **spare sectors**. When a sector fails, the controller permanently remaps its logical address to a spare sector. *(Downside: breaks physical contiguity, adding a slight seek penalty).*
* **Sector Slipping:** Remaps the bad sector *and* shifts every subsequent sector down by one slot to preserve sequential physical order. *(Slower to perform, but keeps sequential reads fast).*

### 1.4 Swap-Space Management
Virtual Memory uses **Swap Space** on secondary storage as an extension of RAM. It can be located in two places:
* **Swap File (inside a normal file system):** Easy to create and resize dynamically, but slower because it must go through file-system directory/inode lookups.
* **Dedicated Swap Partition (raw disk space):** **Much faster** because the OS bypasses the file system entirely and uses a specialized, high-speed raw block manager.

---

## 2. RAID (Redundant Array of Independent Disks)

**RAID** combines multiple physical disks into a single logical storage unit to achieve two goals:
1. **Performance (via Striping):** Splitting data across multiple disks so they can read/write **in parallel**.
2. **Reliability / Fault Tolerance (via Mirroring or Parity):** Storing redundant information so that if a disk dies, **zero data is lost**.

### Core RAID Building Blocks
* **Data Striping:** Breaks a file into blocks/stripes and spreads them across multiple disks (e.g., Block 1 on Disk 1, Block 2 on Disk 2).
* **Mirroring:** Keeps an exact duplicate copy of every disk on a second disk.
* **Parity (XOR):** Computes an extra **Parity Block** using bitwise **XOR** ($\oplus$) across data blocks. If *any* single disk fails, its missing data is mathematically reconstructed by XORing the surviving disks with the parity block!

---

## 3. Common RAID Levels

```mermaid
flowchart TB
    subgraph R0 [RAID 0: Striping]
        R0D1["Disk 1<br/>A1 | A3"]
        R0D2["Disk 2<br/>A2 | A4"]
    end

    subgraph R1 [RAID 1: Mirroring]
        R1D1["Disk 1<br/>A1 | A2"]
        R1D2["Disk 2<br/>A1 | A2"]
    end

    subgraph R5 [RAID 5: Striping + Distributed Parity]
        R5D1["Disk 1<br/>A1 | B1 | P_C"]
        R5D2["Disk 2<br/>A2 | P_B | C1"]
        R5D3["Disk 3<br/>P_A | B2 | C2"]
    end
```

### RAID 0 (Non-Redundant Striping)
* **How It Works:** Stripes data across $N$ disks with **zero redundancy**.
* **Pros:** Maximum read/write speed; **$100\%$ usable capacity**.
* **Cons:** **Zero fault tolerance**—if **even 1 disk fails**, *all* data across the entire array is lost! *(Technically not "Redundant").*

### RAID 1 (Mirroring)
* **How It Works:** Every write is duplicated onto a **mirror disk**.
* **Pros:** **High reliability** (survives failure of 1 disk per mirrored pair); fast reads (can read from both disks in parallel); instant rebuilds.
* **Cons:** **Most expensive**—**$50\%$ storage overhead** (you lose half your total disk capacity).

### RAID 4 (Block-Level Striping + Dedicated Parity Disk)
* **How It Works:** Stripes blocks across $N - 1$ data disks and stores all XOR parity blocks on **one dedicated parity disk**.
* **Pros:** Survives 1 disk failure with much better capacity than RAID 1.
* **Cons:** **Severe Write Bottleneck!** Every single write to *any* data disk must update the **same single parity disk**.

### RAID 5 (Block-Level Striping + Distributed Parity) *(Most Popular)*
* **How It Works:** Fixes RAID 4's bottleneck by **distributing parity blocks evenly across all $N$ disks**.
* **Pros:** Eliminates the single-disk write bottleneck; high read speed; survives **1 disk failure**; high usable capacity ($N - 1$ disks).
* **Cons:** Slower random writes (requires reading old data + old parity to compute new parity); long rebuild times on huge drives.

### RAID 6 (Dual Distributed Parity)
* **How It Works:** Like RAID 5, but computes **two independent parity blocks** ($P$ and $Q$) distributed across all disks.
* **Pros:** Survives **2 simultaneous disk failures**—critical for modern multi-terabyte arrays where a second drive often fails during a slow RAID 5 rebuild.
* **Cons:** Higher write penalty; loses $2$ disks' worth of capacity ($N - 2$ usable).

### RAID 10 / RAID 1+0 (Stripe of Mirrors)
* **How It Works:** First **mirrors** disks into RAID 1 pairs, then **stripes** data across those pairs using RAID 0.
* **Pros:** **Best combination of high speed and high fault tolerance** (no parity calculation overhead; survives 1 failure in *every* mirrored pair).
* **Cons:** Requires at least $4$ disks and has **$50\%$ capacity overhead**.

---

## 4. Master Comparison: RAID Levels ($N$ Disks)

| RAID Level | Technique | Min Disks | Usable Capacity | Fault Tolerance | Read / Write Performance |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **RAID 0** | Striping only | $2$ | $N$ ($100\%$) | **0 disks** | Highest Read / Highest Write |
| **RAID 1** | Mirroring | $2$ | $N/2$ ($50\%$) | **1 disk** *(per pair)* | Fast Read / Moderate Write |
| **RAID 4** | Striping + Dedicated Parity | $3$ | $N - 1$ | **1 disk** | Fast Read / **Slow Write** *(bottleneck)* |
| **RAID 5** | Striping + Distributed Parity | $3$ | $N - 1$ | **1 disk** | Fast Read / Moderate Write |
| **RAID 6** | Striping + Dual Parity | $4$ | $N - 2$ | **2 disks** | Fast Read / Slower Write |
| **RAID 10** | Stripe of Mirrors (1+0) | $4$ | $N/2$ ($50\%$) | **1 disk per pair** | **Very Fast Read & Write** |

---

## 5. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **What is the difference between Low-Level (Physical) Formatting and Logical Formatting?**
>    * *Answer:* **Low-Level Formatting** divides a blank platter into physical sectors with headers, data areas, and ECC trailers so the hardware controller can read/write it. **Logical Formatting** creates the OS-level **File System structures** (Superblock, Inodes, free-space bitmap, root directory) on a partition.
> 2. **Why is RAID 5 almost always preferred over RAID 4?**
>    * *Answer:* In **RAID 4**, all parity blocks live on a single dedicated disk, creating a massive **write bottleneck** because every write must update that one disk. **RAID 5** distributes parity blocks across *all* disks, allowing parallel writes.
> 3. **You have four $4\text{ TB}$ hard drives ($16\text{ TB}$ raw). What is the usable storage capacity under RAID 0, RAID 5, RAID 6, and RAID 10?**
>    * *Answer:*
>      * **RAID 0:** $4 \times 4\text{ TB} = \mathbf{16\text{ TB}}$
>      * **RAID 5:** $(4 - 1) \times 4\text{ TB} = \mathbf{12\text{ TB}}$
>      * **RAID 6:** $(4 - 2) \times 4\text{ TB} = \mathbf{8\text{ TB}}$
>      * **RAID 10:** $(4 / 2) \times 4\text{ TB} = \mathbf{8\text{ TB}}$

---
