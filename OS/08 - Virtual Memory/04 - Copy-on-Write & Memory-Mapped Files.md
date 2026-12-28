# 04 - Copy-on-Write & Memory-Mapped Files

> [!abstract] Chapter Overview
> Beyond simply allowing programs to exceed physical RAM, **Virtual Memory** unlocks powerful operating system optimizations. This chapter covers two of the most important real-world techniques built directly on top of Demand Paging: **Copy-on-Write (CoW)** for ultra-fast process creation, and **Memory-Mapped Files (`mmap`)** for high-speed file I/O and shared memory IPC.

**Previous Chapter:** [[03 - Frame Allocation, Locality & Thrashing]]

---

## 1. Copy-on-Write (CoW)

Recall from Unit 2 that the UNIX `fork()` system call creates a child process as an exact duplicate of the parent's address space.
* **The Naive Problem:** Copying every single page of a $500\text{ MB}$ parent process into new RAM frames for the child is **extremely slow**—and usually **completely wasted**, because the child almost immediately calls `exec()` to replace its entire address space with a new program!

### How Copy-on-Write Works
**Copy-on-Write (CoW)** allows both the **parent** and **child** processes to **initially share the exact same physical RAM frames** instead of copying them.

1. **At `fork()` time:** The OS creates a new Page Table for the child that points to the **same physical frames** as the parent. All shared writable pages are marked **Read-Only (Copy-on-Write)** in *both* Page Tables.
2. **During Reads:** Both parent and child read from the shared frames at full speed with zero copying.
3. **On a Write Attempt:** If either process tries to **modify (write to)** a shared page, the MMU triggers a **Protection Fault (Trap)** to the OS.
4. **Copy on Fault:** The OS allocates a **new physical frame** (from the free-frame pool), **copies only that single page** into the new frame, updates the writing process's Page Table to point to the new writable copy, and restarts the write instruction!

```mermaid
flowchart TB
    subgraph BEFORE [Before Write: Parent & Child Share Page C]
        direction LR
        P1[Parent Process] --> PC1[Page C - Read Only / CoW]
        C1[Child Process] --> PC1
    end

    BEFORE -->|Child writes to Page C<br/>Triggers CoW Fault| AFTER

    subgraph AFTER [After Write: OS Copies Only Page C]
        direction LR
        P2[Parent Process] --> PC_OLD[Original Page C]
        C2[Child Process] --> PC_NEW[New Copy of Page C - Writable]
    end

    style PC_NEW fill:#2f855a,stroke:#22543d,color:#ffffff
```

### Key Details & Optimizations
* **Non-Modifiable Pages (Code):** Read-only pages (like executable program code) are **never** copied and remain shared permanently.
* **Zero-Fill-on-Demand:** When the OS allocates a fresh physical frame for a CoW copy (or for a process's heap/stack), it **erases (zeroes out)** the frame's previous contents first so a process cannot read leftover sensitive data from a previously terminated process.
* **Real-World Usage:** Used by **Linux, Windows, and macOS** for `fork()` / process creation, as well as in modern filesystems (Btrfs, ZFS) and container engines (Docker layers).

---

## 2. Memory-Mapped Files (`mmap`)

Normally, reading a file from disk requires repeated system calls (`open()`, `read()`, `write()`, `lseek()`), which copy data from Disk $\to$ Kernel Buffer $\to$ User-Space Buffer.

**Memory-Mapped Files** allow a disk file (or a portion of it) to be **mapped directly into a process's Virtual Address Space** using the `mmap()` system call (POSIX) or `CreateFileMapping()` (Windows).

### How Memory-Mapped File I/O Works
1. A process calls `mmap()` to map a file on disk to a range of its **virtual memory pages**.
2. **Demand Paging Integration:** The file is **not** immediately loaded into RAM. Instead, when the program reads or writes a byte at that virtual address (just like accessing a normal C array or pointer!), a **Page Fault** occurs, and the OS automatically loads that $4\text{ KB}$ disk block into a physical RAM frame.
3. **Writing Back:** Modifications made in memory are **not** necessarily written to disk immediately—the OS periodically flushes dirty pages back to disk (or immediately when the file is unmapped via `munmap()` / `msync()`).

```mermaid
flowchart LR
    subgraph VAS [Process Virtual Address Space]
        VP[Mapped Virtual Pages]
    end

    subgraph RAM [Physical Memory - RAM]
        PF[Shared Physical Frames]
    end

    subgraph DISK [Secondary Storage]
        F[Disk File Blocks]
    end

    VP <-->|Pointer / Array Access<br/>via MMU| PF
    PF <-->|Demand Paging<br/>Auto Load & Flush| F
```

### Shared Memory IPC via Memory-Mapped Files
If **two or more processes** map the **same file** into their respective virtual address spaces, their Page Tables point to the **same physical RAM frames**:
* Writes made by Process A are **instantly visible** to Process B without any kernel copying!
* This is the primary way modern OSes implement **Shared Memory IPC** and **Shared Dynamic Libraries** (`.dll` on Windows, `.so` on Linux).

### Standard File I/O vs. Memory-Mapped Files

| Feature | Standard File I/O (`read()` / `write()`) | Memory-Mapped Files (`mmap()`) |
| :--- | :--- | :--- |
| **Access Method** | Explicit **System Calls** on every read/write | Direct **Memory Pointers / Array Indexing** |
| **System Call Overhead** | **High** (User $\leftrightarrow$ Kernel mode switch per call) | **Low** (only 1 `mmap()` call + occasional page faults) |
| **Data Copying** | Copied twice (Disk $\to$ Kernel Buffer $\to$ User Buffer) | **Zero extra copies** (Disk $\to$ Page Cache frame directly) |
| **Best Use Case** | Sequential streaming of small files or pipes | Random access to large files, databases, shared libraries |

---

## 3. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **Why does Copy-on-Write make `fork()` dramatically faster in UNIX/Linux?**
>    * *Answer:* Because `fork()` only duplicates the parent's **Page Table** and marks shared pages as Read-Only—zero physical data pages are copied unless one of the processes actually modifies a page.
> 2. **What is Zero-Fill-on-Demand, and why is it a security requirement?**
>    * *Answer:* It is the OS practice of wiping (zeroing out) a physical frame's contents before assigning it to a new process or a CoW copy, preventing the new process from reading sensitive leftover data (like passwords or keys) left behind by a previous process.
> 3. **Why is Memory-Mapped File I/O (`mmap`) often faster than standard `read()`/`write()` system calls for random file access?**
>    * *Answer:* It eliminates repeated User-to-Kernel mode switches (`read`/`write` syscalls) and avoids copying data between Kernel-space buffers and User-space buffers—allowing the process to read/write the OS Page Cache directly via memory pointers.

---
