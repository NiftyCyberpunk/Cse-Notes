
# System Performance Monitoring & eBPF Fundamentals

> [!abstract] Chapter Overview
> Understanding how an Operating System works internally is only half the battle—production engineers also need to **measure, profile, and debug** live systems without slowing them down. This final chapter covers **System-Level Performance Monitoring** (the USE Method and core Linux profiling tools) and **eBPF (Extended Berkeley Packet Filter)**—the revolutionary technology that lets you safely run custom sandboxed programs directly inside the Linux kernel.

**Previous Chapter:** [[03 - Linux Kernel Internals (Architecture, Processes, Memory & Scheduling)]]

---

## 1. System-Level Performance Monitoring

When a production server becomes slow, guessing the bottleneck wastes time. Systems engineers use structured methodologies and kernel telemetry to pinpoint whether the bottleneck is **CPU, Memory, Disk I/O, or Network**.

### 1.1 The USE Method (Brendan Gregg)
For **every hardware/OS resource** (CPU, RAM, Disk, Network Interface), check **three metrics**:
1. **Utilization:** The percentage of time the resource is busy (e.g., CPU at $95\%$ busy).
2. **Saturation:** The degree to which the resource has extra work **queued up waiting** (e.g., Run Queue length $> $ number of CPU cores, or swap activity).
3. **Errors:** Count of error events (e.g., dropped network packets, disk read retries, OOM kills).

### 1.2 Core Linux Performance & Profiling Tools

| Tool | Primary Subsystem | What It Reveals |
| :--- | :--- | :--- |
| **`top` / `htop`** | CPU & Memory (Process-level) | Real-time CPU%, RAM%, Load Average, and top resource-consuming processes. |
| **`vmstat`** | Virtual Memory & CPU | Run queue length (`r`), swap in/out (`si`/`so`), context switches (`cs`), and CPU idle/wait time. |
| **`mpstat`** | Per-CPU Utilization | Breakdown of user (`%usr`), kernel (`%sys`), and I/O wait (`%iowait`) **per individual core** (spots single-threaded bottlenecks). |
| **`iostat`** | Disk I/O | Disk throughput (MB/s), IOPS, average queue length, and disk utilization (`%util`). |
| **`strace`** | System Calls | Intercepts and prints every **system call** (`open`, `read`, `futex`) a process makes. *(High overhead—avoid in heavy production!)* |
| **`perf`** | Hardware & Kernel Profiling | Uses CPU **Performance Monitoring Counters (PMCs)** to sample CPU cycles, cache misses, branch mispredictions, and generate **Flame Graphs**. |

> [!tip] Understanding Linux Load Average (`uptime`)
> A Load Average of `4.00` on a **4-core CPU** means the system is at **$100\%$ capacity** with no queue. A Load Average of `8.00` on a **4-core CPU** means the system is **saturated**—4 tasks are running and 4 are waiting for CPU (or stuck in uninterruptible disk I/O `D` state).

---

## 2. eBPF Fundamentals

Historically, if you wanted to add custom observability, packet filtering, or security enforcement inside the Linux kernel, you had two painful choices:
1. **Modify Kernel Source Code:** Takes years to get merged upstream.
2. **Write a Loadable Kernel Module (LKM):** A single null-pointer bug or infinite loop in an LKM causes a **Kernel Panic** (crashing the entire server!).

**eBPF (Extended Berkeley Packet Filter)** solves this completely: it is a lightweight, **in-kernel virtual machine** that allows user-space applications to safely load and run **sandboxed bytecode programs directly inside the Linux kernel**—with **zero kernel recompilation** and **zero risk of crashing the OS**.

### 2.1 How eBPF Works (End-to-End Architecture)

```mermaid
flowchart TB
    CODE["1. User writes eBPF program<br/>(Restricted C / Rust)"] --> CLANG["2. Compiled via LLVM/Clang<br/>to eBPF Bytecode"]
    CLANG --> SYSCALL["3. Loaded via bpf() syscall"]
    SYSCALL --> VER["4. In-Kernel eBPF Verifier<br/><i>Checks safety, bounds, no infinite loops</i>"]
    VER -->|Rejected| ERR["Load Denied Safely"]
    VER -->|Approved| JIT["5. JIT Compiler<br/><i>Compiles to Native CPU Machine Code</i>"]
    JIT --> HOOK["6. Attached to Kernel Hook<br/>(kprobe, tracepoint, XDP, etc.)"]
    HOOK <--> MAP["eBPF Maps<br/><i>Shared Key-Value Storage</i>"]
    MAP <--> USR["User-Space CLI / Dashboard<br/>(Prometheus, bpftrace, Cilium)"]

    style ERR fill:#c53030,stroke:#742a2a,color:#ffffff
    style VER fill:#2b6cb0,stroke:#1a365d,color:#ffffff
```

### 2.2 Four Core Pillars of eBPF
1. **The eBPF Verifier (Safety Guarantee):**
   * Before *any* eBPF program is allowed to run, the in-kernel **Verifier** statically analyzes every possible execution path:
     * **Guaranteed Termination:** Ensures the program finishes (no unbounded infinite loops).
     * **Memory Safety:** Prevents out-of-bounds memory access or dereferencing invalid pointers.
     * **Privilege Checks:** Ensures the program only calls approved kernel helper functions.
2. **JIT (Just-In-Time) Compiler (Native Speed):**
   * Once verified, the kernel's **JIT Compiler** translates eBPF bytecode directly into **native CPU instructions** (x86-64 / ARM64)—making it execute as fast as native compiled kernel code!
3. **eBPF Maps (Kernel $\leftrightarrow$ User Communication):**
   * Efficient, kernel-resident **key-value data structures** (Hash Tables, Arrays, Ring Buffers, Histograms).
   * eBPF programs write telemetry/counters into Maps inside the kernel; user-space tools read those Maps asynchronously without expensive per-event context switches.
4. **Helper Functions:**
   * A stable API of kernel-provided functions that eBPF programs can call (e.g., `bpf_get_current_pid_tgid()`, `bpf_ktime_get_ns()`, `bpf_map_lookup_elem()`).

---

## 3. eBPF Hooks & Practical Use Cases

eBPF programs are **event-driven**—they only execute when a specific **Kernel Hook** fires:

### Common eBPF Hooks
* **`kprobes` / `kretprobes`:** Dynamically attach to the entry/exit of **almost any Linux kernel function** at runtime.
* **`uprobes`:** Attach to **user-space application functions** (e.g., tracing SSL/TLS libraries or database queries without modifying app code).
* **Tracepoints:** Stable, predefined instrumentation points built into the kernel (e.g., `sched:sched_switch`, `syscalls:sys_enter_openat`).
* **XDP (eXpress Data Path):** Hooks directly into the **network card (NIC) driver** *before* the Linux kernel even allocates a socket buffer (`sk_buff`)—allowing line-rate packet processing at tens of millions of packets per second!

### Three Major Real-World Use Cases
1. **Zero-Overhead Observability & Profiling:**
   * Tools like **`bpftrace`**, **BCC**, and **Pixie** trace disk latency, TCP retransmissions, and CPU flame graphs in production with $< 1\%$ overhead (replacing slow tools like `strace`).
2. **High-Performance Networking & Load Balancing:**
   * **Cilium** (Kubernetes networking) and **Cloudflare's DDoS mitigation** use **eBPF + XDP** to drop malicious DDoS packets at the NIC driver level before they ever consume OS CPU/memory.
3. **Runtime Security & Enforcement:**
   * **Falco** and **Tetragon** monitor system calls and file/network activity directly inside the kernel—instantly detecting or killing containers that exhibit suspicious behavior (like unexpected shell execution or privilege escalation).

---

## 4. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **What are the three metrics checked in the USE Method for performance debugging?**
>    * *Answer:* **Utilization** (how busy the resource is), **Saturation** (how much work is queued waiting for the resource), and **Errors** (hardware or OS error counts).
> 2. **Why is eBPF considered much safer than writing a traditional Loadable Kernel Module (LKM)?**
>    * *Answer:* An LKM runs unchecked in Ring 0—a single bug crashes the entire OS (Kernel Panic). Every **eBPF** program must pass the in-kernel **Verifier**, which mathematically proves memory safety and guaranteed termination before it is allowed to execute.
> 3. **What is the role of eBPF Maps?**
>    * *Answer:* **eBPF Maps** are shared key-value data structures (hash tables, ring buffers, histograms) that allow eBPF programs to maintain state across invocations and efficiently pass data between **Kernel Space** and **User Space**.

---
