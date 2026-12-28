# Linux Kernel Internals (Architecture, Processes, Memory & Scheduling)

> [!abstract] Chapter Overview
> Linux powers the vast majority of cloud servers, supercomputers, containers, and Android devices. Understanding how its kernel actually implements processes, memory allocation, and CPU scheduling bridges theoretical OS concepts with real-world systems engineering. This chapter explores **Linux Kernel Architecture**, **Process Management (`task_struct` & `clone()`)**, **Kernel Memory Management (Buddy & SLUB)**, and **Kernel Scheduling (CFS & EEVDF)**.

**Previous Chapter:** [[02 - Virtualization, Hypervisors & Containers]]

---

## 1. Linux Kernel Architecture

Linux is a **Modular Monolithic Kernel**:
* **Monolithic:** All core subsystems—process scheduling, virtual memory, file systems (VFS), networking stack, and device drivers—run together in a **single shared kernel address space (Ring 0)**. This avoids the expensive IPC overhead of microkernels and delivers maximum speed.
* **Modular (Loadable Kernel Modules — LKMs):** Instead of recompiling the entire kernel to add a new device driver or file system, Linux can **dynamically load and unload `.ko` (Kernel Object) modules** at runtime (`insmod`, `modprobe`, `rmmod`).

```mermaid
flowchart TB
    USR["User Space Applications<br/>(glibc, shells, daemons)"] -->|System Call Interface (SCI)| KERN

    subgraph KERN [Linux Kernel Space — Ring 0]
        direction TB
        PM["Process Management<br/>(Scheduler, clone)"]
        MM["Memory Management<br/>(Buddy, SLUB, Page Cache)"]
        VFS["Virtual File System<br/>(ext4, XFS, /proc, /sys)"]
        NET["Networking Stack<br/>(TCP/IP, Sockets)"]
        LKM["Loadable Kernel Modules<br/>(Device Drivers)"]
    end

    KERN <--> HW["Physical Hardware (CPU, RAM, Disk, NIC)"]
```

### Pseudo / Virtual File Systems (`/proc` and `/sys`)
Linux follows the philosophy *"everything is a file"*—even live kernel state:
* **`/proc` (`procfs`):** A virtual file system generated on-the-fly in RAM exposing live process and kernel info (e.g., `/proc/cpuinfo`, `/proc/meminfo`, `/proc/<PID>/maps`).
* **`/sys` (`sysfs`):** Exposes a structured hierarchy of hardware devices, drivers, and kernel parameters.

---

## 2. Linux Process Management

### `task_struct` (The Linux PCB)
In Linux, the Process Control Block (PCB) is a C struct called **`struct task_struct`**. Every active process and thread in the system has its own `task_struct` linked together in a circular doubly linked list (the **task list**). It stores:
* PID, TGID (Thread Group ID), and parent/child pointers.
* Process state, scheduling priority, and `vruntime`.
* Pointers to its **Memory Descriptor (`mm_struct`)**, **Open File Table (`files_struct`)**, and **Signal Handlers**.

### Threads as Lightweight Processes (`clone()`)
Unlike Windows, the Linux kernel **does not make a strict structural distinction between a process and a thread**—both are simply **tasks** (`task_struct`) created by the same underlying **`clone()`** system call, differing only in *what resources they share*:

* **`fork()` (New Process):** Calls `clone()` with **no sharing flags**—creates a new `task_struct` with its own independent memory space (via Copy-on-Write), file table, and signal handlers.
* **`pthread_create()` (New Thread):** Calls `clone(CLONE_VM | CLONE_FILES | CLONE_FS | CLONE_SIGHAND)`—creates a new `task_struct` that **shares the exact same `mm_struct` (RAM), open files, and signal handlers** with its parent!

### Linux Process States
* **`TASK_RUNNING`:** Either currently executing on a CPU or sitting in a Run Queue ready to run.
* **`TASK_INTERRUPTIBLE`:** Sleeping (waiting for I/O or a lock); can be woken up by a signal.
* **`TASK_UNINTERRUPTIBLE` (`D` state):** Sleeping deeply (usually waiting on critical disk/hardware I/O); **ignores all signals** (even `SIGKILL`!) until the hardware operation completes.
* **`EXIT_ZOMBIE`:** Terminated, but its `task_struct` remains until the parent calls `wait()` to read its exit code.

---

## 3. Linux Memory Management

User processes request memory via `brk()` / `mmap()`, which the kernel satisfies in $4\text{ KB}$ pages. Inside the kernel itself, Linux uses **two layered allocators** to manage physical RAM efficiently:

### 3.1 The Buddy Allocator (Page-Frame Level)
Manages **contiguous physical page frames** in powers of two ($1, 2, 4, 8, \dots, 1024$ pages, i.e., $4\text{ KB}$ up to $4\text{ MB}$):
* **Allocation:** If a request needs $16\text{ KB}$ ($4$ pages) and only a $32\text{ KB}$ block is free, the allocator **splits** the $32\text{ KB}$ block into two $16\text{ KB}$ **"buddies"**, allocates one, and keeps the other on the free list.
* **Deallocation (Coalescing):** When a block is freed, the allocator checks if its adjacent **buddy** is also free. If so, it **merges** them back into a larger block—dramatically reducing **external fragmentation**.

### 3.2 The Slab / SLUB Allocator (Object Level)
The Buddy Allocator's smallest unit is $4\text{ KB}$—way too large for tiny kernel structs like `task_struct`, `inode`, or `dentry` (which are only a few hundred bytes).
* **How SLUB Works:** Requests full $4\text{ KB}$ pages ("slabs") from the Buddy Allocator and **carves them into caches of fixed-size kernel objects**.
* **Benefits:**
  1. Eliminates internal fragmentation for small kernel objects.
  2. **Object Caching:** Frequently created/destroyed structs (like `inode`) are kept pre-initialized in a cache and reused instantly without re-running constructors.

### `kmalloc()` vs. `vmalloc()`
* **`kmalloc()`:** Allocates memory that is **both virtually AND physically contiguous** (backed by SLUB/Buddy). Fast and required for **DMA hardware buffers**, but limited to smaller sizes.
* **`vmalloc()`:** Allocates memory that is **virtually contiguous, but physically scattered** (stitches random frames together via kernel page tables). Used for large buffers (e.g., loading big kernel modules) where physical contiguity isn't needed.

### The OOM (Out-Of-Memory) Killer
Because Linux uses **memory overcommit** (allowing processes to allocate more virtual memory than physical RAM), the system can occasionally run completely out of free frames. When this happens, the kernel invokes the **OOM Killer**, which scores every process (`oom_score` based on RAM usage and priority) and **forcefully terminates (`SIGKILL`) the highest-scoring process** to save the rest of the OS from crashing.

---

## 4. Kernel Scheduling (CFS & EEVDF)

Linux organizes schedulers into modular **Scheduling Classes** (checked in strict priority order):
1. **Deadline (`SCHED_DEADLINE`):** Earliest Deadline First (EDF) for strict real-time tasks.
2. **Real-Time (`SCHED_FIFO`, `SCHED_RR`):** Fixed-priority real-time tasks (priorities $0\text{–}99$).
3. **Fair / Normal (`SCHED_NORMAL`):** All standard user processes.

### Completely Fair Scheduler (CFS)
For over 15 years, Linux's default normal scheduler was **CFS**, designed to approximate an ideal, infinitely divisible CPU where $N$ processes each receive exactly $\frac{1}{N}$ of the CPU:
* **Virtual Runtime (`vruntime`):** Tracks how much CPU time each task has received, **weighted by its `nice` value** ($-20$ highest priority to $+19$ lowest priority).
  * High-priority tasks accumulate `vruntime` **slowly** (getting more real CPU time).
  * Low-priority tasks accumulate `vruntime` **quickly** (getting less real CPU time).
* **Red-Black Tree (`rbtree`):** All runnable tasks are stored in a self-balancing **Red-Black Tree** sorted by `vruntime`.
  * The **leftmost node** always has the **smallest `vruntime`** (the task that has been treated most "unfairly" so far).
  * Picking the next task takes **$O(1)$** (cached leftmost pointer); inserting/updating takes **$O(\log n)$**.

> [!info] Modern Evolution: EEVDF (Linux 6.6+)
> Starting in **Linux 6.6**, **EEVDF (Earliest Eligible Virtual Deadline First)** replaced CFS as the default scheduler. It keeps the Red-Black Tree and `vruntime` fairness model, but adds **virtual deadlines**—allowing latency-sensitive tasks (like audio, UI, or interactive shells) to request shorter time slices and get scheduled faster without sacrificing overall fairness.

---

## 5. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **How does the Linux kernel represent a Thread differently from a Process?**
>    * *Answer:* Structurally, it **doesn't**—both are represented as a `task_struct` created via `clone()`. A thread is simply a task created with sharing flags (`CLONE_VM`, `CLONE_FILES`, etc.) so it shares its address space and open files with other threads in the same thread group.
> 2. **Why does Linux need *both* the Buddy Allocator and the SLUB Allocator?**
>    * *Answer:* The **Buddy Allocator** manages whole $4\text{ KB}$+ physical page frames and prevents external fragmentation via coalescing. The **SLUB Allocator** sits on top of it to carve those pages into small, reusable caches for tiny kernel structs (like `inode` or `task_struct`), eliminating internal fragmentation and speeding up allocation.
> 3. **In Linux's CFS scheduler, how does a lower `nice` value (higher priority) give a process more CPU time?**
>    * *Answer:* CFS always picks the task with the smallest **`vruntime`**. A higher-priority process (lower `nice` value) has its `vruntime` incremented at a **slower rate** per real millisecond of execution, so it stays toward the left side of the Red-Black Tree longer and receives more actual CPU time.

---

**Next Chapter:** [[04 - System Performance Monitoring & eBPF Fundamentals]]