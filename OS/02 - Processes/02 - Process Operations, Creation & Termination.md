# Process Operations, Creation & Termination

> [!abstract] Chapter Overview
> Operating systems must dynamically create, manage, and destroy processes throughout their lifecycle. This chapter covers the fundamental **Process Operations**, dives deep into how new processes are spawned (`fork()` and `exec()`), explains how processes cleanly terminate (`exit()` and `wait()`), and explores edge cases like **Zombie** and **Orphan** processes.

**Previous Chapter:** [[01 - Process Concept, States & PCB]]

---

## 1. Core Process Operations

The OS kernel provides mechanisms for five primary operations on processes:

1. **Creation:** Spawning a new process, assigning it a unique **PID**, allocating memory, and initializing its [[01 - Process Concept, States & PCB|PCB]].
2. **Scheduling / Dispatching:** Selecting a ready process from the Ready Queue and assigning it to the CPU.
3. **Blocking (Waiting):** Suspending a running process when it requests an unavailable resource or slow I/O operation.
4. **Resumption (Wakeup):** Moving a blocked process back to the Ready state once its awaited event completes.
5. **Termination:** Releasing all memory, open files, and I/O devices held by a process and removing its PCB from the system.

---

## 2. Process Creation

A running process can create several new processes via a **create-process system call**.
* The creating process is called the **Parent Process**.
* The newly created process is called the **Child Process**.
* Each child can create its own children, forming a **Process Tree** (rooted at `init` / `systemd` with **PID 1** in Linux/UNIX).

```mermaid
flowchart TB
    INIT[systemd / init<br/>PID = 1] --> LOGIN[login<br/>PID = 8415]
    INIT --> SSHD[sshd<br/>PID = 3028]
    LOGIN --> BASH[bash<br/>PID = 8416]
    BASH --> PS[ps<br/>PID = 9298]
    BASH --> VIM[vim<br/>PID = 9204]
```

### Resource & Execution Options
When a parent creates a child, two design decisions arise:
1. **Resource Sharing:**
   * Parent and child share *all* resources.
   * Child shares a *subset* of parent's resources (prevents a child from overloading the system).
   * Parent and child share *no* resources (child gets resources directly from the OS).
2. **Execution:**
   * Parent and child execute **concurrently**.
   * Parent **waits** until some or all of its children terminate.

### Process Creation in UNIX / Linux: `fork()` and `exec()`
In UNIX-like systems, creating a new program is a **two-step dance**:

1. **`fork()` System Call:**
   * Creates a new child process that is an **exact duplicate** of the parent's address space (same code, data, open files).
   * **Return Value:**
     * Returns `0` to the **Child process**.
     * Returns the **Child's PID** ($> 0$) to the **Parent process**.
     * Returns `-1` if creation failed.
2. **`exec()` Family of System Calls** (e.g., `execlp()`, `execvp()`):
   * Replaces the child's entire memory space with a **new program** loaded from disk.
   * The PID stays the same, but the Text, Data, Heap, and Stack are completely overwritten.

```mermaid
sequenceDiagram
    participant P as Parent Process
    participant C as Child Process

    P->>C: fork() creates duplicate
    Note over P: fork() returns Child PID
    Note over C: fork() returns 0
    P->>P: wait() (blocks until child finishes)
    C->>C: exec() loads new program
    C->>C: Executes new program...
    C-->>P: exit() sends status
    Note over P: Resumes execution
```

> [!tip] Copy-on-Write (CoW) Optimization
> Copying a parent's entire RAM during `fork()` is wasteful—especially if the child immediately calls `exec()` and throws that memory away. Modern OSes use **Copy-on-Write (CoW)**: parent and child initially **share the same physical memory pages** marked as read-only. A physical copy of a page is only made if one of them attempts to *write* (modify) it.

> [!info] Process Creation in Windows
> Unlike UNIX's `fork()` + `exec()`, Windows combines both steps into a single system call: **`CreateProcess()`**, which directly creates a new process and loads the specified executable file into its address space.

---

## 3. Process Termination

A process terminates when it finishes executing its final statement and asks the OS to delete it using the **`exit()`** system call.

### Normal vs. Abnormal Termination
* **Normal Exit:** The process finishes its task and calls `exit(status)`. It returns a status code (typically `0` for success) to its parent via **`wait()`**. All resources (memory, open files, I/O buffers) are deallocated by the OS.
* **Abnormal Termination (Abort):** A parent process (or the OS) forcibly terminates a child (e.g., `kill()` in UNIX, `TerminateProcess()` in Windows) for reasons such as:
  * The child has exceeded its allocated resource usage.
  * The task assigned to the child is no longer required.
  * The parent is exiting, and the OS does not allow a child to continue without its parent.

### Cascading Termination
In some operating systems, if a parent process terminates (normally or abnormally), **all of its children—and grandchildren—must also be terminated** by the OS. This phenomenon is called **Cascading Termination**.

---

## 4. Special Cases: Zombie vs. Orphan Processes

When parent and child lifetimes fall out of sync, two classic OS edge cases occur:

### 1. Zombie Process (`<defunct>`)
* **What it is:** A child process that has **finished execution (`exit()`)**, so its memory and resources are freed, **but its entry (PCB) still remains in the process table** because its parent has not yet called `wait()` to read its exit status.
* **Is it harmful?** A single zombie consumes almost no RAM or CPU, but if a buggy parent spawns thousands of children without calling `wait()`, the system can run out of available **PIDs**.
* **How it's cleared:** As soon as the parent calls `wait()` (or if the parent itself terminates, allowing `init`/`systemd` to adopt and reap the zombie).

### 2. Orphan Process
* **What it is:** A child process that is **still running**, even though its **parent process has already terminated** (without calling `wait()`).
* **How the OS handles it:** In Linux/UNIX, orphan processes are immediately **adopted by `init` / `systemd` (PID 1)**, which becomes their new parent and periodically calls `wait()` to cleanly reap them when they finish.

| Feature | Zombie Process | Orphan Process |
| :--- | :--- | :--- |
| **Child State** | **Terminated** (finished execution) | **Running** (still active) |
| **Parent State** | **Alive**, but hasn't called `wait()` | **Terminated** (already exited) |
| **Resource Impact** | Holds a **PID & PCB slot** in the process table | Consumes normal CPU & RAM |
| **Resolution** | Parent calls `wait()`, or parent dies | Adopted by `init` / `systemd` (PID 1) |

---

## 5. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **If a C program executes `fork(); fork(); fork();` sequentially, how many total processes (including the original parent) will exist?**
>    * *Answer:* $2^3 = 8$ total processes ($2^n$ for $n$ consecutive `fork()` calls, meaning $2^n - 1$ new child processes).
> 2. **Why does `fork()` return `0` to the child and the child's PID to the parent?**
>    * *Answer:* A child only has *one* parent (and can easily look up its parent's PID using `getppid()`). A parent, however, can have *many* children, so it needs `fork()` to return each specific child's PID to track or `wait()` for them.
> 3. **Can you kill a Zombie process using `kill -9 <PID>`?**
>    * *Answer:* **No.** A zombie process is *already dead*. To remove it from the process table, the parent must call `wait()`, or you must kill the **parent process** so `init`/`systemd` adopts and reaps the zombie.

---

**Next Chapter:** [[03 - Scheduling Queues & Context Switching]]