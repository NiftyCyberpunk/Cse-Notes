# CPU Scheduling Fundamentals, Metrics & Gantt Charts

> [!abstract] Chapter Overview
> **CPU Scheduling** is the basis of multiprogrammed operating systems. By switching the CPU among ready processes, the OS keeps the processor productive and responsive. This chapter covers the **CPU–I/O Burst Cycle**, the roles of the **CPU Scheduler** and **Dispatcher**, **Preemptive vs. Non-Preemptive** scheduling, the **5 core scheduling metrics**, and how **Gantt Charts** are used to trace and evaluate scheduling algorithms.

---

## 1. Introduction to CPU Scheduling & the CPU–I/O Burst Cycle

Whenever the CPU becomes idle, the operating system must select one of the processes in the **Ready Queue** to be executed next. The core objective of CPU scheduling is to **maximize CPU utilization** by ensuring the processor always has a process to run.

### The CPU–I/O Burst Cycle
Process execution is not one continuous block of computation—it alternates between two repeating phases:
1. **CPU Burst:** Executing instructions on the CPU (e.g., arithmetic, loops, logic).
2. **I/O Burst:** Waiting for an I/O operation to complete (e.g., reading a file from disk, waiting for network packets or keyboard input).

Every process begins with a **CPU burst**, followed by an **I/O burst**, then another **CPU burst**, and so on, until the final CPU burst ends with a system request to terminate (`exit()`).

```mermaid
flowchart LR
    C1[CPU Burst<br/><i>load, add, store</i>] --> IO1[I/O Burst<br/><i>wait for disk read</i>]
    IO1 --> C2[CPU Burst<br/><i>process data</i>]
    C2 --> IO2[I/O Burst<br/><i>wait for write</i>]
    IO2 --> C3[Final CPU Burst<br/><i>exit</i>]
```

* **I/O-Bound Program:** Typically has **many very short CPU bursts** (e.g., text editors, web browsers).
* **CPU-Bound Program:** Typically has a **few very long CPU bursts** (e.g., video rendering, scientific simulations).

---

## 2. CPU Scheduler & Dispatcher

### CPU Scheduler (Short-Term Scheduler)
* **Role:** Selects one process from the **Ready Queue** (in RAM) and allocates the CPU to it using a specific scheduling algorithm.
* The Ready Queue does *not* have to be a simple FIFO queue—it can be a priority queue, a tree, or an unordered linked list depending on the algorithm.

### Dispatcher
* **Role:** The kernel module that actually **gives control of the CPU** to the process selected by the Short-Term Scheduler.
* **Three Core Functions of the Dispatcher:**
  1. Performing a **Context Switch** (saving old PCB, loading new PCB).
  2. Switching from **Kernel Mode** back to **User Mode**.
  3. Jumping to the proper location in the user program (restoring the **Program Counter**) to resume execution.

> [!info] Dispatch Latency
> The time it takes for the dispatcher to stop one process and start another running is called **Dispatch Latency**. Because the dispatcher runs on every single context switch, it must be as fast as possible.

---

## 3. Preemptive vs. Non-Preemptive Scheduling

CPU scheduling decisions may take place under **four specific circumstances**:
1. A process switches from **Running $\rightarrow$ Waiting** (e.g., an I/O request or `wait()`).
2. A process switches from **Running $\rightarrow$ Ready** (e.g., when a timer interrupt occurs or time quantum expires).
3. A process switches from **Waiting $\rightarrow$ Ready** (e.g., at completion of I/O).
4. A process **Terminates** (Running $\rightarrow$ Terminated).

### Non-Preemptive Scheduling (Cooperative)
* Scheduling occurs **only** under circumstances **1 and 4**.
* Once the CPU is allocated to a process, the process **keeps the CPU until it finishes** or voluntarily releases it (by requesting I/O).
* *Pros:* Simple, low context-switch overhead, fewer race conditions on shared kernel data.
* *Cons:* Poor responsiveness—a single long CPU-bound process can monopolize the CPU.

### Preemptive Scheduling
* Scheduling can occur under **all four circumstances (1, 2, 3, and 4)**.
* The OS can **forcibly interrupt** a running process and move it back to the Ready Queue (e.g., when its time slice expires or a higher-priority process arrives).
* *Pros:* High responsiveness; essential for time-sharing, desktop, and real-time OSes.
* *Cons:* Higher context-switch overhead; requires careful synchronization when accessing shared kernel data structures.

| Feature | Non-Preemptive Scheduling | Preemptive Scheduling |
| :--- | :--- | :--- |
| **CPU Release** | Voluntary (I/O wait or termination) | Involuntary (OS can interrupt at any time) |
| **Decision Points** | Circumstances 1 & 4 only | Circumstances 1, 2, 3, & 4 |
| **Responsiveness** | Low (risk of monopolization) | **High** (ideal for interactive systems) |
| **Overhead** | Low | Higher (frequent context switches) |
| **Examples** | FCFS, Non-Preemptive SJF | SRTF, Round Robin, Preemptive Priority |

---

## 4. Scheduling Criteria & Performance Metrics

Different scheduling algorithms have different properties. To compare them objectively, we measure **five standard criteria**:

### 1. CPU Utilization *(Maximize)*
* The percentage of time the CPU is actively doing useful work (not idle).
* In real systems, it typically ranges from $40\%$ (lightly loaded) to $90\%$ (heavily loaded).

### 2. Throughput *(Maximize)*
* The **number of processes completed per unit of time**.
$$\text{Throughput} = \frac{\text{Number of Completed Processes}}{\text{Total Time Taken}}$$

### 3. Turnaround Time — TAT *(Minimize)*
* The **total time** from when a process is submitted (**Arrival Time**, $AT$) to when it finishes execution (**Completion Time**, $CT$).
* It includes time spent waiting in the Ready Queue, executing on the CPU, and doing I/O.
$$\text{TAT} = CT - AT$$

### 4. Waiting Time — WT *(Minimize)*
* The **total amount of time** a process spends **waiting in the Ready Queue** (not executing on the CPU).
* Since Turnaround Time equals Burst Time ($BT$) plus Waiting Time:
$$\text{WT} = \text{TAT} - BT$$

### 5. Response Time — RT *(Minimize)*
* The time from the submission of a request (**Arrival Time**, $AT$) until the **first response is produced** (the time it *first* gets the CPU, $\text{First CPU Time}$)—*not* the time it takes to finish.
$$\text{RT} = \text{First CPU Time} - AT$$

> [!tip] Waiting Time vs. Response Time
> * In **Non-Preemptive** algorithms, a process runs to completion as soon as it first gets the CPU, so $\text{WT} = \text{RT}$.
> * In **Preemptive** algorithms (like Round Robin), a process might get the CPU quickly (low **RT**), get preempted, and wait several more times before finishing (higher **WT**). For interactive users, **Response Time** is often the most noticeable metric.

---

## 5. Gantt Charts

A **Gantt Chart** is a horizontal timeline bar chart that illustrates **which process is executing on the CPU at every unit of time**. It is the standard visual tool for tracing scheduling algorithms and calculating $CT$, $TAT$, $WT$, and $RT$.

> [!example] Mini Walkthrough: Reading a Gantt Chart
> Suppose we have two processes:
> * $P_1$: $AT = 0$, $BT = 4$
> * $P_2$: $AT = 1$, $BT = 3$
>
> **Gantt Chart (FCFS):**
> ```
> |    P1    |   P2   |
> 0          4        7
> ```
>
> **Deriving the Metrics from the Chart:**
> * **For $P_1$:**
>   * $CT = 4$
>   * $TAT = CT - AT = 4 - 0 = 4$
>   * $WT = TAT - BT = 4 - 4 = 0$
>   * $RT = 0 - 0 = 0$
> * **For $P_2$:**
>   * $CT = 7$
>   * $TAT = CT - AT = 7 - 1 = 6$
>   * $WT = TAT - BT = 6 - 3 = 3$
>   * $RT = 4 - 1 = 3$
> * **Averages:**
>   * $\text{Average TAT} = \frac{4 + 6}{2} = 5.0$
>   * $\text{Average WT} = \frac{0 + 3}{2} = 1.5$

---

## 6. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **What is the difference between Turnaround Time (TAT) and Waiting Time (WT)?**
>    * *Answer:* **Turnaround Time** is the *entire* lifespan of a process from arrival to completion (waiting + execution). **Waiting Time** counts *only* the time spent sitting idle in the Ready Queue ($\text{WT} = \text{TAT} - BT$).
> 2. **Under which two scheduling circumstances is an algorithm strictly Non-Preemptive?**
>    * *Answer:* When scheduling only happens as a process moves from **Running $\rightarrow$ Waiting** (voluntary I/O wait) or **Running $\rightarrow$ Terminated** (process finishes).
> 3. **What are the three responsibilities of the Dispatcher?**
>    * *Answer:* (1) Switching context (PCB save/load), (2) Switching to User Mode, and (3) Jumping to the proper instruction (Program Counter) in the user program.

---

**Next Chapter:** [[02 - Basic Scheduling Algorithms - FCFS, SJF & SRTF]]