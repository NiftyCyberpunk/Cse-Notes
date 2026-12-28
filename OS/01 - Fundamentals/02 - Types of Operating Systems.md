# Types of Operating Systems

> [!abstract] Chapter Overview
> Operating systems are designed differently depending on the hardware they run on and the goals they prioritize (throughput, responsiveness, reliability, or real-time guarantees). This chapter breaks down the **7 major types of Operating Systems**, their mechanics, pros/cons, and real-world examples.

**Previous Chapter:** [[01 - Introduction, Goals & Evolution]]

---

## 1. Batch Operating System

In a **Batch OS**, users do not interact directly with the computer. Instead, each user prepares their job on an offline device (historically punched cards or magnetic tape) and submits it to a computer operator. The operator groups jobs with similar requirements into **batches** and feeds them to the computer sequentially.

```mermaid
flowchart LR
    J1[Job 1] --> OP[Operator]
    J2[Job 2] --> OP
    J3[Job 3] --> OP
    OP --> B1[Batch A<br/><i>Similar Jobs</i>]
    OP --> B2[Batch B<br/><i>Similar Jobs</i>]
    B1 --> CPU[CPU / OS]
    B2 --> CPU
```

* **Advantages:**
  * Reduces manual setup time by grouping similar jobs together.
  * Multiple users can share the batch system efficiently.
  * Minimal idle time between consecutive jobs.
* **Disadvantages:**
  * **No direct user interaction** during execution (hard to debug).
  * **CPU sits idle** whenever a job waits for slow I/O operations.
  * **Starvation:** Long-running jobs can delay shorter jobs behind them in the queue.
* **Real-World Examples:** Payroll systems, bank statement generation, early IBM mainframes (IBSYS).

---

## 2. Multiprogramming Operating System

A **Multiprogramming OS** keeps **multiple jobs in main memory (RAM) at the same time**. The CPU executes one job; as soon as that job needs to wait for an I/O operation (like reading from disk), the OS immediately switches the CPU to another ready job in memory.

```mermaid
flowchart TB
    subgraph RAM [Main Memory]
        OS[Operating System]
        P1[Process 1 - Waiting for I/O]
        P2[Process 2 - Running on CPU]
        P3[Process 3 - Ready]
    end
    P2 <--> CPU((Single CPU))
```

* **Core Goal:** Maximize **CPU utilization** so the processor is never idle as long as there is work to do.
* **Advantages:**
  * High CPU utilization and system throughput.
  * Shorter response times compared to simple batch systems.
* **Disadvantages:**
  * Requires **CPU Scheduling** and **Memory Management** (added OS complexity).
  * Still lacks true interactivity—a CPU-bound process can monopolize the CPU until it finishes or requests I/O (non-preemptive).
* **Real-World Examples:** Early IBM OS/360, modern server background job runners.

---

## 3. Multitasking Operating System

A **Multitasking OS** is a logical extension of multiprogramming. It allows a **single user** to run multiple applications simultaneously (e.g., listening to music while browsing the web and compiling code) by rapidly switching the CPU between tasks using **preemptive scheduling**.

* **How it works:** The OS gives each task a small slice of CPU time (called a **time quantum**). Because the switching happens in milliseconds, it creates the illusion of parallel execution on a single CPU core.
* **Advantages:**
  * Smooth, responsive user experience.
  * Efficient sharing of CPU and memory across multiple active apps.
* **Disadvantages:**
  * Frequent **context switching** adds slight CPU overhead.
  * Requires more RAM to hold multiple active applications.
* **Real-World Examples:** Windows, macOS, Linux desktops, Android, iOS.

---

## 4. Time-Sharing Operating System

A **Time-Sharing OS** applies multitasking to **multiple users** connected to the same system simultaneously (often via terminals or remote sessions). Each user gets a tiny, fixed slice of CPU time (**time quantum**) in a round-robin fashion.

> [!info] Multitasking vs. Time-Sharing
> The underlying mechanism (preemptive time-slicing) is virtually identical. The distinction is mostly **perspective**:
> * **Multitasking** usually refers to a *single user* running multiple apps.
> * **Time-Sharing** emphasizes *multiple users* sharing a single central computer interactively.

* **Core Goal:** Minimize **response time** so every user feels they have their own dedicated machine.
* **Advantages:**
  * Equal opportunity for every user/task to get CPU time.
  * Reduces CPU idle time and avoids software duplication.
* **Disadvantages:**
  * Security and data integrity concerns since multiple users share one machine.
  * Performance degrades if too many users log in simultaneously.
* **Real-World Examples:** UNIX, Multics, Linux servers with multiple SSH users.

---

## 5. Multiprocessing Operating System

A **Multiprocessing OS** runs on a system equipped with **two or more physical CPUs (or CPU cores)** that share the same main memory, system bus, and clock. Unlike multitasking (which *simulates* parallelism on one core), multiprocessing achieves **true parallel execution**.

```mermaid
flowchart TB
    CPU1[CPU Core 1] <--> BUS[Shared System Bus]
    CPU2[CPU Core 2] <--> BUS
    CPU3[CPU Core 3] <--> BUS
    BUS <--> RAM[Shared Main Memory]
```

### Two Types of Multiprocessing
1. **Symmetric Multiprocessing (SMP):** All CPUs are equal; each runs an identical copy of the OS and can execute any process. *(Used in almost all modern laptops, phones, and servers).*
2. **Asymmetric Multiprocessing (AMP):** A master-slave model where one master CPU controls the system and assigns specific tasks to slave CPUs.

* **Advantages:**
  * **Higher Throughput:** More work completed in less time.
  * **Increased Reliability (Fault Tolerance):** If one CPU fails, the others can continue running (graceful degradation).
* **Disadvantages:**
  * Complex OS design (requires synchronization, locks, and cache coherence).
  * More expensive hardware.
* **Real-World Examples:** Modern Windows, Linux, macOS running on multi-core Intel/AMD/Apple Silicon chips.

---

## 6. Distributed Operating System

A **Distributed OS** manages a collection of **independent, networked computers (nodes)**—each with its own CPU and memory—and makes them appear to the user as a **single coherent system**.

```mermaid
flowchart LR
    N1[Node 1<br/>CPU + RAM] <--> NET((High-Speed<br/>Network))
    N2[Node 2<br/>CPU + RAM] <--> NET
    N3[Node 3<br/>CPU + RAM] <--> NET
    NET <--> N4[Node 4<br/>CPU + RAM]
```

* **Key Trait:** **Loosely coupled** systems (no shared memory or shared clock; nodes communicate via message passing over a network).
* **Advantages:**
  * **Resource Sharing:** A node can use files, printers, or compute power on another node.
  * **Scalability:** Easy to add new machines to the cluster.
  * **High Reliability:** Failure of one node does not crash the entire system.
* **Disadvantages:**
  * Network failure can halt communication between nodes.
  * Complex security, synchronization, and distributed file management.
* **Real-World Examples:** LOCUS, Amoeba, Plan 9 (and modern cluster concepts inspired by them, like Kubernetes/cloud clusters).

---

## 7. Real-Time Operating System (RTOS)

A **Real-Time OS** is designed for applications where **time constraints are critical**. The correctness of the system depends not only on the logical result of a computation, but also on **the exact time at which the result is produced**.

### Hard RTOS vs. Soft RTOS

| Feature | Hard Real-Time OS | Soft Real-Time OS |
| :--- | :--- | :--- |
| **Deadline Policy** | Missing a deadline is a **total system failure**. | Missing a deadline degrades quality, but is **tolerable**. |
| **Response Time** | Strictly deterministic (microseconds/milliseconds). | Fast, but not strictly guaranteed. |
| **Virtual Memory** | Rarely used (unpredictable page fault delays). | Supported. |
| **Examples** | Airbag controllers, pacemakers, missile guidance, aircraft flight control. | Video/audio streaming, VR headsets, online gaming, multimedia systems. |

* **Advantages:**
  * Deterministic, predictable response times.
  * Maximum utilization of devices and systems with minimal context-switch latency.
  * Often very small memory footprint (ideal for embedded systems).
* **Disadvantages:**
  * Very limited multitasking (focuses on a few critical tasks).
  * Complex, specialized algorithms that are expensive to develop and test.
* **Real-World Examples:** FreeRTOS, VxWorks, QNX, RTLinux.

---

## 8. Master Comparison Matrix

| OS Type | Primary Goal | User Interaction | CPU Execution | Key Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Batch** | High throughput for similar jobs | None | Sequential (1 job at a time) | Payroll, billing, bulk data processing |
| **Multiprogramming** | Maximize CPU utilization | Low / None | Concurrent (switches on I/O wait) | Mainframes, server job queues |
| **Multitasking** | User convenience & responsiveness | High (Single user) | Preemptive time-slicing | Personal computers, smartphones |
| **Time-Sharing** | Fair & fast response for many users | High (Multi-user) | Preemptive time-slicing | Multi-user servers, remote terminals |
| **Multiprocessing** | True parallelism & reliability | High | Parallel (Multiple CPUs/cores) | Modern desktops, servers, supercomputers |
| **Distributed** | Resource sharing & scalability | High | Parallel across networked nodes | Cloud computing, scientific clusters |
| **Real-Time (RTOS)** | Meeting strict time deadlines | Low / Automated | Deterministic priority-based | Robotics, medical devices, avionics |

---

## 9. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **What is the core difference between Multiprogramming and Time-Sharing?**
>    * *Answer:* **Multiprogramming** switches the CPU only when a process voluntarily waits for I/O (maximizing CPU utilization). **Time-Sharing** forcibly switches the CPU after a fixed time quantum (minimizing user response time).
> 2. **How does a Multiprocessing OS differ from a Distributed OS?**
>    * *Answer:* **Multiprocessing** is *tightly coupled* (multiple CPUs share the same RAM and clock). **Distributed** is *loosely coupled* (independent machines with their own CPU and RAM communicating over a network).
> 3. **Why is Virtual Memory usually avoided in a Hard RTOS?**
>    * *Answer:* Because a page fault introduces unpredictable disk I/O delays, which could cause the system to miss a critical deadline.

---

**Next Chapter:** [[03 - OS Components, Kernel & Structures]]