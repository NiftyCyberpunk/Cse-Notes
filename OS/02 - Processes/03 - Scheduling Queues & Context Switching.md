# Scheduling Queues & Context Switching

> [!abstract] Chapter Overview
> With dozens or hundreds of processes competing for a few CPU cores and I/O devices, the OS organizes them into **Scheduling Queues**. This chapter explains how processes flow through these queues, the three types of **Schedulers** that move them, and the exact mechanics of **Context Switching** when the CPU shifts from one process to another.

**Previous Chapter:** [[02 - Process Operations, Creation & Termination]]

---

## 1. Process Scheduling Queues

As processes enter the system and move through their lifecycle states (see [[01 - Process Concept, States & PCB]]), the OS places their **PCBs** into linked lists called **Scheduling Queues**.

There are **three primary types** of scheduling queues:

1. **Job Queue:**
   * Contains **all processes** in the system (including newly submitted jobs waiting on secondary storage to be loaded into main memory).
2. **Ready Queue:**
   * Contains all processes currently residing in **main memory (RAM)** that are **ready and waiting** to execute on the CPU.
   * Typically implemented as a linked list of PCB pointers (or a priority queue / red-black tree in modern OSes like Linux).
3. **Device (Waiting) Queues:**
   * Contains processes waiting for a **specific I/O device** (e.g., Disk Queue, Printer Queue, Network Queue).
   * **Each I/O device has its own separate device queue.**

### Queueing Diagram (Process Flow)

```mermaid
flowchart LR
    RQ[Ready Queue] --> CPU((CPU))
    CPU --> EXIT[Terminated / Exit]
    CPU -->|I/O Request| DQ[I/O Device Queue]
    DQ --> IO((I/O Device))
    IO --> RQ
    CPU -->|Time Slice Expired| RQ
    CPU -->|fork()| CH[Child Executes]
    CH --> RQ
    CPU -->|Wait for Interrupt| INT[Interrupt Occurs]
    INT --> RQ
```

---

## 2. Types of Schedulers

A process migrates between the various scheduling queues throughout its lifetime. The OS uses **three distinct schedulers** to select processes from these queues:

### 1. Long-Term Scheduler (Job Scheduler)
* **Role:** Selects processes from the **Job Queue** (on disk) and loads them into **main memory (Ready Queue)** for execution.
* **Frequency:** Executes **infrequently** (seconds or minutes apart), so it can afford to take time making smart decisions.
* **Key Responsibility:** Controls the **Degree of Multiprogramming** (the number of processes currently in memory).
* **Process Mix:** Must select a balanced mix of:
  * **I/O-Bound Processes:** Spend most of their time doing I/O (many short CPU bursts).
  * **CPU-Bound Processes:** Spend most of their time doing heavy computation (few very long CPU bursts).
  * *Why?* If all processes are I/O-bound, the Ready Queue is often empty (CPU sits idle). If all are CPU-bound, I/O devices sit idle.

### 2. Short-Term Scheduler (CPU Scheduler)
* **Role:** Selects one process from the **Ready Queue** and allocates the **CPU** to it.
* **Frequency:** Executes **very frequently** (every few milliseconds—e.g., every $10\text{–}100\text{ ms}$).
* **Key Requirement:** Must be **extremely fast**. If it takes $10\text{ ms}$ to pick a process that only runs for $100\text{ ms}$, then $9\%$ of CPU time is wasted just on scheduling!

### 3. Medium-Term Scheduler (Swapper)
* **Role:** Temporarily removes (swaps out) partially executed processes from **RAM to secondary storage (disk)** to reduce the degree of multiprogramming and free up memory. Later, it swaps them back into RAM (**Swapping**).
* **When it's used:** Common in time-sharing systems when RAM is heavily overloaded or when a process has been waiting/idle for a long time.

### Schedulers Comparison Table

| Feature | Long-Term Scheduler | Short-Term Scheduler | Medium-Term Scheduler |
| :--- | :--- | :--- | :--- |
| **Other Name** | Job Scheduler | CPU Scheduler | Swapper |
| **Speed / Frequency** | Slowest (infrequent) | **Fastest** (milliseconds) | Medium |
| **Controls** | Degree of Multiprogramming | CPU allocation | Swapping (reduces multiprogramming) |
| **State Transition** | New $\rightarrow$ Ready | Ready $\rightarrow$ Running | Ready/Waiting $\leftrightarrow$ Suspended |
| **Presence in Modern OS** | Minimal or absent in desktop OSes (e.g., Windows/Linux) | **Always present** | Present in time-sharing / virtual memory OSes |

---

## 3. Context Switching

When an interrupt occurs or a process's time slice expires, the OS must switch the CPU from the current process ($P_0$) to another process ($P_1$). This operation is called a **Context Switch**.

**Context** refers to the complete CPU state of a process—its **Program Counter (PC)**, **CPU registers**, **memory-management info**, and **process state**—all stored inside its **PCB**.

### Step-by-Step Context Switch Flow

```mermaid
sequenceDiagram
    participant P0 as Process P0
    participant OS as OS Kernel
    participant P1 as Process P1

    Note over P0: Executing on CPU
    P0->>OS: Interrupt or System Call
    Note over OS: 1. Save P0's state into PCB_0
    Note over OS: 2. Load P1's state from PCB_1
    OS->>P1: Dispatch P1
    Note over P1: Executing on CPU
    P1->>OS: Interrupt or System Call
    Note over OS: 3. Save P1's state into PCB_1
    Note over OS: 4. Load P0's state from PCB_0
    OS->>P0: Resume P0
    Note over P0: Resumes exact instruction
```

### Why Context Switching Is Pure Overhead
* During a context switch, the system does **no useful user work**—the CPU is strictly saving and loading kernel metadata.
* **Typical Time:** Ranges from a few **microseconds** to tens of microseconds depending on hardware speed, memory speed, and the number of registers to copy.
* **Hidden Costs (Indirect Overhead):**
  * **Cache Pollution:** The new process's data isn't in the L1/L2 CPU caches yet, causing frequent cache misses.
  * **TLB Flush:** Switching address spaces often requires flushing or tagging the Translation Lookaside Buffer (TLB), slowing down initial memory lookups.

> [!tip] Dispatcher vs. Scheduler
> * **Short-Term Scheduler:** *Decides* which ready process should run next.
> * **Dispatcher:** The actual kernel module that gives control of the CPU to the selected process (performs the **context switch**, flips from Kernel Mode to User Mode, and jumps to the process's Program Counter).
> * The time it takes for the dispatcher to stop one process and start another is called **Dispatch Latency**.

---

## 4. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **What is the Degree of Multiprogramming, and which scheduler controls it?**
>    * *Answer:* It is the total number of processes currently residing in main memory (RAM). It is primarily controlled by the **Long-Term Scheduler** (and temporarily reduced by the **Medium-Term Scheduler** via swapping).
> 2. **Why is Context Switching considered pure overhead?**
>    * *Answer:* Because while the CPU is saving one PCB and loading another, no user application instructions are being executed. Additionally, it incurs indirect penalties like CPU cache misses and TLB flushes.
> 3. **How does a Dispatcher differ from the Short-Term Scheduler?**
>    * *Answer:* The **Short-Term Scheduler** runs the scheduling algorithm to *choose* the next process. The **Dispatcher** actually *executes* the switch (context switch + mode switch + jumping to the new PC).

---

**Next Chapter:** [[04 - IPC Fundamentals-Shared Memory & Message Passing]]