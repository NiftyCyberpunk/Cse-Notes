# Thread Types, Multithreading Models & Thread Libraries

> [!abstract] Chapter Overview
> Threads can be managed either in **User Space** by a runtime library or directly in **Kernel Space** by the Operating System. This chapter compares **User-Level Threads (ULT)** and **Kernel-Level Threads (KLT)**, explores how they map to each other through **Multithreading Models**, and introduces the most widely used **Thread Libraries**.

**Previous Chapter:** [[01 - Thread Fundamentals & Process vs Thread]]

---

## 1. User-Level Threads (ULT) vs. Kernel-Level Threads (KLT)

### User-Level Threads (ULT)
* **Where they live:** Managed entirely in **User Space** by a user-level thread library (the OS kernel is completely unaware of them).
* **How the Kernel sees it:** The kernel only sees a single-threaded process and schedules the process as a whole.
* **Advantages:**
  * **Extremely Fast:** Thread creation, management, and context switching require **no kernel intervention** (no expensive User $\leftrightarrow$ Kernel mode switches).
  * **Portable:** Can run on *any* OS, even one that does not natively support kernel threads.
* **Disadvantages:**
  * **Blocking System Call Problem:** If *one* user thread makes a blocking system call (e.g., reading from disk), the kernel blocks the **entire process**—halting all other user threads inside it.
  * **No True Parallelism:** Because the kernel only assigns one CPU core to the process, multiple ULTs cannot run simultaneously on multiple cores.

### Kernel-Level Threads (KLT)
* **Where they live:** Supported and managed directly by the **OS Kernel** (e.g., Windows, Linux, macOS).
* **How the Kernel sees it:** The kernel maintains a TCB for every thread and schedules each thread individually onto available CPU cores.
* **Advantages:**
  * **True Parallelism:** Multiple threads from the same process can run simultaneously on different CPU cores.
  * **Non-Blocking Isolation:** If one thread blocks on I/O, the kernel simply schedules another ready thread from the *same* process.
* **Disadvantages:**
  * **Higher Overhead:** Creating, destroying, and switching KLTs requires system calls and mode switches, making them slower than ULTs.

### ULT vs. KLT Comparison Table

| Feature | User-Level Threads (ULT) | Kernel-Level Threads (KLT) |
| :--- | :--- | :--- |
| **Managed By** | User-level thread library | Operating System Kernel |
| **Kernel Awareness** | Unaware of individual threads | Fully aware of every thread |
| **Creation & Switching Speed** | **Very Fast** (no mode switch) | **Slower** (requires Kernel Mode switch) |
| **Blocking System Call** | Blocks the **entire process** | Blocks **only the calling thread** |
| **Multicore Parallelism** | **No** (single core per process) | **Yes** (true parallel execution) |
| **Examples** | POSIX Pthreads (user-mode), Green threads, Go goroutines *(hybrid)* | Windows threads, Linux `clone()` threads, macOS threads |

---

## 2. Multithreading Models

A **Multithreading Model** defines the relationship between **User-Level Threads** (created by the application) and **Kernel-Level Threads** (scheduled by the OS).

```mermaid
flowchart TB
    subgraph M1 [1. Many-to-One]
        direction TB
        U1A[User T1] --> K1[Kernel T1]
        U1B[User T2] --> K1
        U1C[User T3] --> K1
    end

    subgraph M2 [2. One-to-One]
        direction TB
        U2A[User T1] --> K2A[Kernel T1]
        U2B[User T2] --> K2B[Kernel T2]
        U2C[User T3] --> K2C[Kernel T3]
    end

    subgraph M3 [3. Many-to-Many]
        direction TB
        U3A[User T1] --> K3A[Kernel T1]
        U3B[User T2] --> K3A
        U3B --> K3B[Kernel T2]
        U3C[User T3] --> K3B
    end
```

### 1. Many-to-One Model
* **Mapping:** Maps **many user-level threads** to a **single kernel thread**.
* **Pros:** Thread management is done in user space, so it is very fast and efficient.
* **Cons:**
  * Entire process blocks if any single thread makes a blocking system call.
  * Cannot take advantage of multi-core CPUs (only one thread can access the kernel at a time).
* **Examples:** Early Solaris Green Threads, GNU Portable Threads.

### 2. One-to-One Model
* **Mapping:** Maps **each user-level thread** directly to its **own dedicated kernel thread**.
* **Pros:**
  * Provides **more concurrency**—if one thread blocks, others continue running.
  * Allows **true parallelism** on multi-core processors.
* **Cons:**
  * Creating a user thread requires creating a corresponding kernel thread, which adds memory/CPU overhead. Most systems restrict the total number of threads a process can create.
* **Examples:** **Linux**, **Windows**, **macOS** (the dominant model in modern general-purpose OSes).

### 3. Many-to-Many Model
* **Mapping:** Multiplexes **many user-level threads** onto a **smaller or equal number of kernel threads**.
* **Pros:**
  * Developers can create as many user threads as needed without overwhelming the kernel.
  * Corresponding kernel threads can run in parallel on a multi-core system.
  * If a thread makes a blocking call, the kernel can schedule another thread for execution.
* **Cons:** Very complex to implement in both the OS kernel and user-space runtime.
* **Examples:** Windows ThreadFiber package, older Solaris versions, and modern language runtimes like **Go (Goroutines)** and **Erlang**.

> [!info] Two-Level Model (Variation)
> A slight variation of **Many-to-Many** that still multiplexes many user threads onto fewer kernel threads, **but also allows a specific user thread to be permanently bound to a dedicated kernel thread** (useful for high-priority or real-time tasks).

---

## 3. Thread Libraries

A **Thread Library** provides programmers with an API for creating and managing threads. There are three primary thread libraries in widespread use today:

### 1. POSIX Pthreads (`pthread.h`)
* **Type:** A **specification** (IEEE 1003.1c standard), *not* a specific implementation. OS designers implement it however they choose (usually One-to-One on Linux/macOS).
* **Platforms:** UNIX, Linux, macOS, Solaris.
* **Key Functions:** `pthread_create()`, `pthread_join()`, `pthread_exit()`, `pthread_mutex_lock()`.

### 2. Windows Threads
* **Type:** A **Kernel-Level** library built directly into the Win32 API (uses the One-to-One model).
* **Platforms:** Microsoft Windows.
* **Key Functions:** `CreateThread()`, `WaitForSingleObject()`, `ExitThread()`.

### 3. Java Threads
* **Type:** Managed by the **Java Virtual Machine (JVM)**, which maps Java threads directly to the underlying host OS's native thread library (e.g., Windows Threads on Windows, Pthreads on Linux).
* **Creation Methods:**
  1. Extending the `Thread` class and overriding `run()`.
  2. Implementing the `Runnable` interface (preferred) and passing it to a `Thread` object.
  3. Using modern `ExecutorService` / **Thread Pools** (Implicit Threading).

> [!tip] Implicit Threading
> Manually managing hundreds of threads is error-prone. Modern development relies heavily on **Implicit Threading**, where the creation and management of threads is transferred from the programmer to compilers and runtime libraries (e.g., **Thread Pools**, **OpenMP**, **Apple Grand Central Dispatch (GCD)**).

---

## 4. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **Why do modern operating systems like Linux and Windows predominantly use the One-to-One model despite its higher overhead compared to Many-to-One?**
>    * *Answer:* Because modern CPUs are **multi-core**, and the One-to-One model allows true parallel execution across cores while preventing a single blocking I/O call from freezing the entire application. Hardware is now fast enough that the kernel-thread overhead is acceptable.
> 2. **What is the "Blocking System Call Problem" in User-Level Threads?**
>    * *Answer:* Because the OS kernel is unaware of user-level threads, it views the entire process as a single execution unit. If one ULT invokes a blocking system call (like disk read), the kernel puts the *entire process* into the Waiting state, halting all other ready ULTs in that process.
> 3. **Is POSIX Pthreads an implementation or a specification?**
>    * *Answer:* It is a **specification** (API standard). Different UNIX-like operating systems provide their own underlying implementations of it.

---

**Next Chapter:** [[03 - Multicore Programming, Concurrency & Parallelism]]