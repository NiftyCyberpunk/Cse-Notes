# IPC Fundamentals: Shared Memory & Message Passing

> [!abstract] Chapter Overview
> Processes running concurrently in an operating system often need to exchange data and coordinate their actions. This chapter introduces **Inter-Process Communication (IPC)** and compares its two foundational architectural models: **Shared Memory** and **Message Passing**.

**Previous Chapter:** [[03 - Scheduling Queues & Context Switching]]

---

## 1. Independent vs. Cooperating Processes

Processes executing concurrently in an OS fall into two categories:

1. **Independent Process:** Cannot affect or be affected by the execution of any other process. It does not share data with any other process.
2. **Cooperating Process:** Can affect or be affected by other processes—typically by sharing data or exchanging messages.

### Why Allow Process Cooperation?
* **Information Sharing:** Multiple users or apps may need concurrent access to the same file or database.
* **Computation Speedup:** Breaking a large task into subtasks that run in parallel across multiple CPU cores.
* **Modularity:** Dividing system functions into separate, specialized processes (e.g., a web browser running separate processes for UI, rendering, and plugins).
* **Convenience:** Allowing a single user to run multiple connected tasks at once (e.g., piping the output of one command into another).

To cooperate, processes require an **Inter-Process Communication (IPC)** mechanism.

---

## 2. The Two Fundamental Models of IPC

```mermaid
flowchart LR
    subgraph SM [Model 1: Shared Memory]
        direction TB
        PA1[Process A] <--> MEM[Shared Memory Region]
        PB1[Process B] <--> MEM
        K1[OS Kernel<br/><i>Used ONLY for initial setup</i>]
    end

    subgraph MP [Model 2: Message Passing]
        direction TB
        PA2[Process A] -->|send| K2[OS Kernel<br/><i>Message Queue / Mailbox</i>]
        K2 -->|receive| PB2[Process B]
    end
```

---

## 3. Model 1: Shared Memory

In the **Shared Memory** model, a region of main memory (RAM) is established that is **shared** by cooperating processes. Processes can then exchange information simply by reading and writing data to that shared region.

### How It Works
1. Normally, the OS prevents one process from accessing another process's memory.
2. To use shared memory, two or more processes explicitly agree to remove this restriction using a system call (e.g., `shm_open()` and `mmap()` in POSIX).
3. **Crucial Advantage:** Once the shared memory region is attached to their address spaces, **the OS Kernel is no longer involved**. All subsequent reads and writes happen at raw RAM speed.
4. **Crucial Responsibility:** The **application programmers** (not the OS) are responsible for ensuring processes do not overwrite each other's data simultaneously (requires synchronization like locks or semaphores).

### Classic Example: The Producer–Consumer Problem
A standard paradigm for cooperating processes:
* **Producer Process:** Produces information/data and places it into a shared buffer.
* **Consumer Process:** Consumes information/data from that shared buffer.

There are two types of buffers used:
* **Unbounded Buffer:** Places no practical limit on the size of the buffer. The consumer may have to wait for new items, but the producer can always produce new items.
* **Bounded Buffer:** Assumes a fixed buffer size ($N$). The consumer must wait if the buffer is **empty**, and the producer must wait if the buffer is **full**.

---

## 4. Model 2: Message Passing

In the **Message Passing** model, processes communicate by exchanging structured messages without sharing any memory space. It is especially useful in **distributed systems** (where processes live on different computers across a network) and for exchanging smaller amounts of data.

It relies on two core operations managed by the OS Kernel:
* `send(message)`
* `receive(message)`

### Three Key Design Dimensions of Message Passing

#### A. Naming (Direct vs. Indirect Communication)
1. **Direct Communication:** Processes must explicitly name each other.
   * `send(P, message)` — Send a message to process $P$.
   * `receive(Q, message)` — Receive a message from process $Q$.
   * *Trait:* Exactly one link exists between each pair of communicating processes.
2. **Indirect Communication:** Messages are sent to and received from **Mailboxes** (also called **Ports**), which are objects with unique IDs.
   * `send(A, message)` — Send a message to mailbox $A$.
   * `receive(A, message)` — Receive a message from mailbox $A$.
   * *Trait:* Much more flexible—multiple processes can share a single mailbox.

#### B. Synchronization (Blocking vs. Non-Blocking)
Message passing can be either **synchronous (blocking)** or **asynchronous (non-blocking)**:

* **Blocking Send:** The sending process is blocked until the message is received by the receiving process or by the mailbox.
* **Non-Blocking Send:** The sending process sends the message and immediately resumes execution.
* **Blocking Receive:** The receiver blocks until a message is available.
* **Non-Blocking Receive:** The receiver retrieves either a valid message or a `null` immediately without waiting.

> [!info] Rendezvous
> When **both** `send()` and `receive()` are **blocking**, the communication is called a **Rendezvous** between the sender and receiver.

#### C. Buffering
Whether communication is direct or indirect, messages reside in a temporary queue with one of three capacities:
1. **Zero Capacity:** Maximum length is $0$. The link cannot hold any waiting messages; the sender *must* block until the recipient receives the message.
2. **Bounded Capacity:** Finite length $n$. Up to $n$ messages can wait in the queue; if the queue is full, the sender must block.
3. **Unbounded Capacity:** Potentially infinite length. Any number of messages can wait, so the sender never blocks.

---

## 5. Comparison: Shared Memory vs. Message Passing

| Feature | Shared Memory | Message Passing |
| :--- | :--- | :--- |
| **Speed** | **Faster** (operates at memory speed after initial setup) | **Slower** (every `send`/`receive` requires a system call & kernel copy) |
| **OS Kernel Involvement** | Only required during **initial setup** | Required for **every** message exchange |
| **Synchronization** | Managed by the **programmer** (prone to race conditions) | Managed by the **OS Kernel** (easier to implement safely) |
| **Best Used For** | Large volumes of data on the **same machine** | Smaller data, or processes across a **network (Distributed OS)** |
| **Conflict Resolution** | Complex (needs mutexes/semaphores) | Simple (no shared memory to corrupt) |

---

## 6. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **Why is Shared Memory generally faster than Message Passing on a single machine?**
>    * *Answer:* In Shared Memory, system calls are only needed to *establish* the shared region. After that, all data exchanges are normal memory reads/writes with zero kernel overhead. In Message Passing, every message requires a system call and copying data into and out of kernel space.
> 2. **What is the difference between Direct and Indirect Message Passing?**
>    * *Answer:* In **Direct** communication, the sender and receiver must explicitly name each other. In **Indirect** communication, messages are routed through an intermediate **Mailbox (Port)**, allowing many-to-many communication.
> 3. **What is a "Rendezvous" in IPC?**
>    * *Answer:* A state where both `send()` and `receive()` are **blocking (synchronous)**, forcing the sender and receiver to meet at the exact same point in execution to exchange the message.

---

**Next Chapter:** [[05 - IPC Mechanisms-Pipes, Signals & Sockets]]