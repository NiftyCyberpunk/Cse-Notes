# Multiprocessor, NUMA & Distributed Systems

> [!abstract] Chapter Overview
> Single-core CPUs hit physical power and heat walls decades ago. Modern computing scales by combining **multiple processors** inside a single machine—or connecting **thousands of independent machines** over a network. This chapter explores **Multiprocessor Systems**, **Symmetric Multiprocessing (SMP)**, **NUMA Architecture**, and the fundamentals of **Distributed Systems**.

---

## 1. Multiprocessor Systems

A **Multiprocessor System** has two or more CPUs (or cores) working together in close communication, sharing the computer bus, clock, memory, and peripheral devices.

### Tightly Coupled vs. Loosely Coupled Systems
* **Tightly Coupled (Multiprocessors):** Multiple CPUs share a **single physical main memory** and are controlled by a **single Operating System**. Communication happens at memory speed (nanoseconds).
* **Loosely Coupled (Distributed Systems):** Independent computers (nodes), each with its **own private memory and OS**, connected via a **network**. Communication happens via message passing (microseconds to milliseconds).

### Asymmetric vs. Symmetric Multiprocessing
1. **Asymmetric Multiprocessing (AMP):**
   * Uses a **Master–Slave (Boss–Worker)** relationship.
   * One **Master CPU** runs the OS kernel, handles all I/O, and schedules tasks; **Slave CPUs** only execute user processes assigned by the master.
   * *Drawback:* The master CPU becomes a severe **bottleneck** and a **single point of failure**.
2. **Symmetric Multiprocessing (SMP):**
   * **All CPUs are peers**—every processor runs an identical copy of the OS kernel and can execute any process or handle any interrupt.
   * *Standard in virtually all modern OSes (Linux, Windows, macOS).*

---

## 2. Symmetric Multiprocessing (SMP)

In an **SMP** system, all processors share a **single unified physical memory (UMA — Uniform Memory Access)** where every CPU takes the **exact same time** to access any memory address.

```mermaid
flowchart TB
    subgraph CPUS [Symmetric Processors]
        C1["CPU 0<br/>(L1/L2 Cache)"]
        C2["CPU 1<br/>(L1/L2 Cache)"]
        C3["CPU 2<br/>(L1/L2 Cache)"]
        C4["CPU 3<br/>(L1/L2 Cache)"]
    end

    C1 & C2 & C3 & C4 <--> BUS[Shared System Bus / Interconnect]
    BUS <--> RAM[Shared Physical Memory / RAM]
```

### Key OS & Hardware Challenges in SMP
1. **Cache Coherence:**
   * Each CPU has its own private L1/L2 cache. If CPU 0 modifies variable `X` in its cache, CPU 1's cached copy of `X` becomes **stale**.
   * **Hardware Solution:** Cache coherence protocols (like **MESI** — *Modified, Exclusive, Shared, Invalid*) automatically snoop the bus and invalidate or update stale cache lines across cores.
2. **Processor Affinity:**
   * When a process runs on CPU 0, its working set warms up CPU 0's cache. Migrating it to CPU 1 forces a **cold cache** (massive cache misses).
   * **Soft Affinity:** The OS scheduler *tries* to keep a process on the same CPU, but may migrate it for load balancing.
   * **Hard Affinity:** The process explicitly restricts itself to a specific subset of CPUs (e.g., via `sched_setaffinity()` in Linux).
3. **Load Balancing:**
   * Keeps all CPUs evenly utilized so one core isn't overloaded while another sits idle:
     * **Push Migration:** A periodic kernel task checks loads and *pushes* processes from busy CPUs to idle ones.
     * **Pull Migration:** An idle CPU *pulls* a waiting process from a busy CPU's ready queue.
4. **Scalability Limit:**
   * As you add more CPUs (e.g., $64+$ cores), the **shared memory bus saturates**, creating severe contention. This leads directly to **NUMA**.

---

## 3. NUMA Architecture (Non-Uniform Memory Access)

To scale beyond a handful of cores without saturating a single shared memory bus, modern multi-socket servers use **NUMA (Non-Uniform Memory Access)**.

* **How It Works:** The system is divided into **NUMA Nodes**. Each node contains a group of CPU cores paired with its **own local RAM controller**. Nodes are connected to each other via a high-speed interconnect (e.g., **Intel UPI** or **AMD Infinity Fabric**).
* **The "Non-Uniform" Latency:**
  * **Local Memory Access:** Accessing RAM attached directly to the CPU's own node is **very fast**.
  * **Remote Memory Access:** Accessing RAM attached to *another* node requires hopping across the interconnect, which is **significantly slower** (higher latency, lower bandwidth).

```mermaid
flowchart LR
    subgraph N0 [NUMA Node 0]
        CPU0[CPUs 0–15] <-->|Fast Local Access| RAM0[Local RAM 0]
    end

    subgraph N1 [NUMA Node 1]
        CPU1[CPUs 16–31] <-->|Fast Local Access| RAM1[Local RAM 1]
    end

    N0 <==>|Slower Remote Access<br/>UPI / Infinity Fabric| N1
```

### NUMA-Aware Operating Systems
An OS that ignores NUMA will suffer terrible performance. Modern kernels (like Linux) are **NUMA-aware**:
* **First-Touch Allocation Policy:** When a process allocates memory, the OS places the physical page frames in the **local RAM of the NUMA node** where the thread first touches (writes to) that memory.
* **NUMA-Aware Scheduling:** The scheduler strongly prefers keeping a thread on the **same NUMA node** where its memory pages reside, migrating across nodes only as a last resort.

---

## 4. Distributed Systems

A **Distributed System** is a collection of **independent, loosely coupled computers (nodes)** connected via a network that appears to its users as a **single coherent system**.

### Core Characteristics & Goals
1. **No Shared Memory or Global Clock:** Nodes communicate strictly via **Message Passing** (TCP/IP, RPC, REST/gRPC). Because physical clocks drift slightly on every machine, distributed systems rely on **Logical Clocks** (e.g., **Lamport Timestamps** or **Vector Clocks**) to order events.
2. **Transparency:** Hiding the distributed nature from users:
   * *Location Transparency:* Users don't need to know which physical server holds a file.
   * *Replication Transparency:* Users don't know data is copied across 3 servers for reliability.
   * *Failure Transparency:* If one server crashes, another seamlessly takes over.
3. **Fault Tolerance & Consensus:**
   * In a cluster of $1,000$ servers, hardware failures happen *daily*.
   * Distributed systems use **Replication** and **Consensus Algorithms** (such as **Paxos** and **Raft**) so surviving nodes agree on the system's state even when some nodes crash or network partitions occur.

### SMP vs. NUMA vs. Distributed Systems

| Feature | SMP (UMA) | NUMA | Distributed System |
| :--- | :--- | :--- | :--- |
| **Memory Model** | Single shared RAM | Shared address space, physically local/remote RAM | **No shared RAM** (private memory per node) |
| **Memory Latency** | Uniform (same everywhere) | **Non-uniform** (local fast, remote slower) | Network latency (message passing) |
| **Operating System** | Single OS instance | Single NUMA-aware OS instance | **Separate OS** on each node |
| **Scalability** | Low–Moderate (bus bottleneck) | High (multi-socket servers) | **Massive** (thousands of machines) |
| **Fault Isolation** | Low (1 kernel panic crashes all) | Low (1 kernel panic crashes all) | **High** (1 node crash doesn't stop the cluster) |

---

## 5. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **Why is Processor Affinity important in an SMP system?**
>    * *Answer:* Keeping a process running on the same CPU preserves its warm **L1/L2 cache** data. Migrating it to another core forces expensive cache misses while the new core's cache reloads its working set.
> 2. **What problem does NUMA solve compared to traditional SMP (UMA)?**
>    * *Answer:* Traditional SMP suffers from **memory bus contention** when many CPUs compete for a single shared RAM bus. **NUMA** gives each group of CPUs its own local memory controller, dramatically increasing total memory bandwidth at the cost of slower remote-node accesses.
> 3. **Why do Distributed Systems use Logical Clocks (like Lamport Timestamps) instead of relying purely on physical wall-clock time?**
>    * *Answer:* Physical quartz clocks on different machines inevitably **drift** out of sync, making it impossible to reliably determine which event happened first across two servers using raw timestamps alone.

---

**Next Chapter:** [[02 - Virtualization, Hypervisors & Containers]]