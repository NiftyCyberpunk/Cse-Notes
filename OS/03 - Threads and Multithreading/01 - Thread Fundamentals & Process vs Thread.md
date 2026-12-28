# Thread Fundamentals & Process vs Thread

> [!abstract] Chapter Overview
> A **Thread** is the basic unit of CPU utilization inside a process—often called a **Lightweight Process (LWP)**. This chapter explains how threads work inside a process's address space, what resources they share versus keep private, how they compare to full processes, and the four major benefits of multithreading.

---

## 1. Introduction to Threads

Traditionally, a process had a single thread of control, meaning it could only perform one task at a time. A **Multithreaded Process** contains multiple threads of execution running concurrently within the **same address space**.

* **Real-World Example:** In a web browser, one thread renders images/text, another fetches data from the network, and a third handles user scrolling and clicks—all inside the same browser process.

### Shared vs. Private Resources in a Multithreaded Process

```mermaid
flowchart TB
    subgraph ST [Single-Threaded Process]
        direction TB
        S_SH[Shared / Process Space<br/>Code | Data | Heap | Files]
        S_PR[Thread 1<br/>Registers | PC | Stack]
        S_SH --- S_PR
    end

    subgraph MT [Multi-Threaded Process]
        direction TB
        M_SH[Shared Process Space<br/>Code | Data | Heap | Open Files]
        subgraph Threads [Private Per Thread]
            direction LR
            T1[Thread 1<br/>Registers<br/>PC<br/>Stack]
            T2[Thread 2<br/>Registers<br/>PC<br/>Stack]
            T3[Thread 3<br/>Registers<br/>PC<br/>Stack]
        end
        M_SH --- Threads
    end
```

* **Shared Among All Threads of a Process:**
  * **Code (Text) Section:** The compiled program instructions.
  * **Data Section:** Global and static variables.
  * **Heap:** Dynamically allocated memory.
  * **OS Resources:** Open files, network sockets, and signals.
* **Private to Each Individual Thread:**
  * **Thread ID (TID):** Unique identifier for the thread.
  * **Program Counter (PC):** Tracks which instruction *this specific thread* is currently executing.
  * **CPU Registers:** Current working variables of the thread.
  * **Stack:** Local variables, function parameters, and return addresses for *this thread's* function calls.

> [!info] Thread Control Block (TCB)
> Just as the OS maintains a **PCB** for every process, it maintains a **Thread Control Block (TCB)** for every thread. The TCB is much smaller than a PCB because it only stores thread-specific info (TID, Thread State, PC, Registers, Stack Pointer, and a pointer back to its parent PCB).

---

## 2. Process vs. Thread

| Feature | Process | Thread |
| :--- | :--- | :--- |
| **Definition** | A program in execution (Heavyweight). | A segment/unit of execution within a process (Lightweight). |
| **Memory Space** | Has its own **isolated** address space. | **Shares** the address space (Code, Data, Heap) of its parent process. |
| **Creation Cost** | **High** (OS must allocate new memory, page tables, PCB). | **Low** (Only needs a new stack and TCB; $10\times\text{–}30\times$ faster than process creation). |
| **Context Switching** | **Slower** (Requires switching page tables, flushing caches/TLB). | **Faster** (Same address space—only saves/restores registers, PC, and stack pointer). |
| **Communication** | Requires explicit **IPC** (Pipes, Sockets, Shared Memory). | **Direct & Fast** (Simply read/write shared global variables or heap memory). |
| **Isolation / Fault Tolerance** | **High** — If one process crashes, other processes are unaffected. | **Low** — If one thread crashes (e.g., segmentation fault), the **entire process** terminates. |
| **Synchronization** | Less frequent (isolated by default). | **Critical** — Shared memory easily causes race conditions without locks/mutexes. |

---

## 3. Benefits of Multithreading

Multithreaded programming provides **four major advantages**:

1. **Responsiveness:**
   * Allows a program to continue running even if part of it is blocked or performing a lengthy operation.
   * *Example:* In a word processor, if one thread is busy saving a massive document or running spell-check, the UI thread still responds immediately when you type or scroll.
2. **Resource Sharing:**
   * Processes can only share resources through complex IPC techniques (Shared Memory or Message Passing).
   * Threads **automatically share** the memory and open files of the process to which they belong, making data sharing effortless.
3. **Economy:**
   * Allocating memory and resources for process creation is costly. Because threads share the resources of their parent process, it is far more **economical** to create and context-switch threads than processes.
4. **Scalability:**
   * The benefits of multithreading are greatly amplified on **multiprocessor / multi-core** architectures, where multiple threads can run **truly in parallel** on different CPU cores. A single-threaded process can only ever utilize one core, no matter how many cores the CPU has.

---

## 4. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **Why must every thread have its own Stack and Program Counter, even though threads share the Heap and Data sections?**
>    * *Answer:* Because each thread executes independently and may be calling different functions at different points in the code simultaneously. Each needs its own **PC** to know its next instruction and its own **Stack** to hold its local variables and function call history without corrupting other threads.
> 2. **Why is a thread context switch significantly faster than a process context switch?**
>    * *Answer:* Threads within the same process share the same virtual address space. Switching between them does **not** require changing the memory-management page tables or flushing the TLB (Translation Lookaside Buffer)—only CPU registers, PC, and stack pointers are swapped.
> 3. **What is the biggest reliability drawback of using threads instead of separate processes?**
>    * *Answer:* **Lack of memory isolation.** Because all threads share the same address space, a fatal error (like a null-pointer dereference or buffer overflow) in a single thread will crash the entire process and all its sibling threads.

---

**Next Chapter:** [[02 - Thread Types, Multithreading Models & Thread Libraries]]