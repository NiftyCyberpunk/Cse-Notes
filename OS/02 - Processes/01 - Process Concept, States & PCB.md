# Process Concept, States & PCB

> [!abstract] Chapter Overview
> A **Process** is the fundamental unit of work in a modern operating system. This chapter distinguishes a passive program from an active process, breaks down how a process is laid out in memory, traces its lifecycle through **Process States**, and examines the **Process Control Block (PCB)**—the kernel data structure that tracks every process.

---

## 1. Program vs. Process

A **Program** is a passive entity—just a file containing a list of instructions stored on secondary storage (like an `.exe` or binary file on disk).
A **Process** is an active entity—a **program in execution**, loaded into main memory (RAM) with its own CPU state, memory space, and system resources.

| Feature | Program | Process |
| :--- | :--- | :--- |
| **Nature** | Passive entity (static code on disk) | Active entity (dynamic execution in RAM) |
| **Lifespan** | Permanent (exists until deleted from disk) | Temporary (exists only during execution) |
| **Resource Needs** | Only disk space | CPU time, RAM, open files, I/O devices |
| **Multiplicity** | One program file on disk | Multiple processes can run from the **same** program (e.g., two Chrome windows) |

---

### Process Memory Layout
When a program is loaded into RAM to become a process, the OS divides its allocated memory into **four distinct sections**:

```mermaid
flowchart TB
    subgraph Memory [Process Address Space in RAM]
        direction TB
        S[Stack<br/><i>Local variables, function parameters, return addresses</i><br/>↓ Grows Downward]
        F[Free Space]
        H[Heap<br/><i>Dynamically allocated memory: malloc / new</i><br/>↑ Grows Upward]
        D[Data Section<br/><i>Global & static variables</i>]
        T[Text Section<br/><i>Compiled machine code / instructions</i>]
    end

    S --- F --- H --- D --- T
```

1. **Text (Code) Section:** Contains the compiled executable instructions. Usually **read-only** so a process cannot accidentally modify its own code.
2. **Data Section:** Stores global and static variables (often split into *initialized data* and *uninitialized data / BSS*).
3. **Heap:** Memory dynamically allocated at runtime (e.g., `malloc()` in C, `new` in C++/Java). Grows **upward** toward higher memory addresses.
4. **Stack:** Stores temporary data for function calls—local variables, function parameters, and return addresses. Grows **downward** toward lower memory addresses.

> [!tip] Stack Overflow vs. Heap Exhaustion
> Because the **Stack** and **Heap** grow toward each other in the same free space, the OS monitors their boundaries. If deep recursion pushes the Stack into the Heap (or past its limit), a **Stack Overflow** occurs.

---

## 2. Process States

As a process executes, it changes **state**. The state of a process is defined in part by its current activity.

### The Standard 5-State Model
1. **New:** The process is being created (loaded from disk, PCB is being initialized).
2. **Ready:** The process is in main memory and **waiting to be assigned to a CPU** by the scheduler.
3. **Running:** Instructions are currently being executed by a CPU core. *(On a single-core CPU, at most **one** process can be in the Running state at any instant).*
4. **Waiting (Blocked):** The process cannot continue until some external event occurs (e.g., disk I/O completion, waiting for user input, or waiting for a lock/signal).
5. **Terminated (Exit):** The process has finished execution (or was killed) and is waiting for the OS to reclaim its resources and PCB.

> [!info] Extended 7-State Model (Swapping / Suspension)
> When main memory (RAM) becomes full, the Medium-Term Scheduler (see [[03 - Scheduling Queues & Context Switching]]) can swap processes out to disk, adding two **Suspended** states:
> * **Suspended Ready:** Process is ready to run, but currently swapped out to disk.
> * **Suspended Waiting (Blocked):** Process is waiting for an event *and* swapped out to disk.

---

## 3. Process State Transition Diagram

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Ready : Admitted (Long-Term Scheduler)
    Ready --> Running : Scheduler Dispatch (Short-Term)
    Running --> Ready : Interrupt / Time Quantum Expired
    Running --> Waiting : I/O or Event Wait
    Waiting --> Ready : I/O or Event Completion
    Running --> Terminated : Exit / Completion
    Terminated --> [*]
```

### Key Transitions Explained
* **New → Ready (`Admitted`):** The OS approves the process and loads it into the Ready Queue in RAM.
* **Ready → Running (`Dispatch`):** The CPU Scheduler picks the process and performs a context switch to start executing it.
* **Running → Ready (`Preemption / Interrupt`):** The process's time slice expires, or a higher-priority process arrives, forcing it back to the Ready Queue.
* **Running → Waiting (`Block`):** The process requests a slow operation (like reading a file) and voluntarily gives up the CPU.
* **Waiting → Ready (`Wakeup`):** The I/O finishes (signaled via a hardware interrupt), so the process moves back to Ready—**never** directly to Running.
* **Running → Terminated (`Exit`):** The process completes its final instruction or encounters a fatal error.

---

## 4. Process Control Block (PCB)

Every process is represented inside the OS kernel by a data structure called the **Process Control Block (PCB)** (also called a **Task Control Block** or `task_struct` in Linux).

Think of the PCB as the **ID card and save-file** of a process. Whenever the OS pauses a process to run another one ([[03 - Scheduling Queues & Context Switching|Context Switching]]), it saves everything needed to resume that process later inside its PCB.

```mermaid
flowchart TB
    subgraph PCB [Process Control Block]
        direction TB
        A[Process ID - PID]
        B[Process State]
        C[Program Counter - PC]
        D[CPU Registers]
        E[CPU Scheduling Info]
        F[Memory Management Info]
        G[Accounting Information]
        H[I/O Status Information]
    end
```

### Contents of a PCB
1. **Process ID (PID):** A unique integer identifying the process (plus Parent PID / PPID).
2. **Process State:** Current state (`New`, `Ready`, `Running`, `Waiting`, `Terminated`).
3. **Program Counter (PC):** The memory address of the **next instruction** to be executed for this process.
4. **CPU Registers:** Accumulators, index registers, stack pointers, and general-purpose registers. Must be saved during interrupts so the process resumes accurately.
5. **CPU Scheduling Information:** Process priority, pointers to scheduling queues, and other scheduling parameters.
6. **Memory-Management Information:** Base and limit registers, page tables, or segment tables belonging to the process.
7. **Accounting Information:** Amount of CPU time used, time limits, process start time, and account numbers.
8. **I/O Status Information:** List of I/O devices allocated to the process and a table of open files.

---

## 5. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **Can two processes share the same Text section, and why?**
>    * *Answer:* Yes. If you open two instances of the same program, their **Text (code)** section is identical and read-only, so the OS can share it in RAM. However, each process *must* have its own separate **Data, Heap, and Stack** sections.
> 2. **Why can a process NEVER transition directly from Waiting to Running?**
>    * *Answer:* Because the CPU may already be busy executing another process. Once an I/O event completes, the process becomes **Ready** and must wait in the Ready Queue for the CPU scheduler to dispatch it.
> 3. **Where are PCBs stored, and why can't user programs modify them directly?**
>    * *Answer:* PCBs are stored in a protected area of **Kernel Memory** (accessible only in Kernel Mode). Allowing user programs to edit PCBs directly would break memory protection, scheduling fairness, and system security.

---

**Next Chapter:** [[02 - Process Operations, Creation & Termination]]