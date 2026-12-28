# Multilevel Queues & Algorithm Comparison

> [!abstract] Chapter Overview
> Real-world operating systems run a mix of completely different workloads—system daemons, interactive desktop apps, and long-running background batch jobs. A single scheduling algorithm rarely fits all of them. This chapter covers **Multilevel Queue (MLQ)** and **Multilevel Feedback Queue (MLFQ)** scheduling, followed by a **Master Comparison Matrix** of all 7 CPU scheduling algorithms.

**Previous Chapter:** [[03 - Priority Scheduling & Round Robin (RR)]]

---

## 1. Multilevel Queue (MLQ) Scheduling

**Multilevel Queue (MLQ)** partitions the single Ready Queue into **several separate queues** based on process type, priority, or memory requirements.

* **Permanent Assignment:** Each process is **permanently assigned** to one specific queue upon creation (e.g., foreground interactive processes go to one queue; background batch processes go to another). **Processes do NOT move between queues.**
* **Independent Algorithms:** Each queue can have its **own scheduling algorithm** (e.g., **Round Robin** for interactive foreground jobs, **FCFS** for background batch jobs).

```mermaid
flowchart LR
    subgraph Queues [Priority-Ordered Ready Queues]
        direction TB
        Q1["Queue 1 (Highest): System Processes — RR (q=4)"]
        Q2["Queue 2: Interactive Processes — RR (q=8)"]
        Q3["Queue 3: Batch Processes — FCFS"]
        Q4["Queue 4 (Lowest): Student / Background Jobs — FCFS"]
    end

    Q1 --> CPU((CPU))
    Q2 --> CPU
    Q3 --> CPU
    Q4 --> CPU
```

### Scheduling *Between* the Queues
In addition to scheduling *within* each queue, the OS must decide how to allocate the CPU *across* queues. There are two common approaches:
1. **Fixed-Priority Preemptive Scheduling:**
   * Higher-priority queues have absolute priority over lower-priority queues. For example, no process in the Batch Queue can run unless the System and Interactive queues are completely empty.
   * *Drawback:* **Starvation** of lower-priority queues.
2. **Time-Slicing Between Queues:**
   * Each queue gets a fixed percentage of CPU time (e.g., $80\%$ to the Foreground/Interactive Queue using RR, and $20\%$ to the Background/Batch Queue using FCFS).
   * *Advantage:* Prevents starvation.

* **Advantages:** Low scheduling overhead; cleanly separates interactive and batch workloads.
* **Disadvantages:** **Inflexible**—a process cannot change queues even if its behavior changes (e.g., a batch job that becomes interactive); risk of starvation under fixed priority.

---

## 2. Multilevel Feedback Queue (MLFQ) Scheduling

**Multilevel Feedback Queue (MLFQ)** is the most general and widely used scheduling framework in modern OSes. It solves MLQ's inflexibility by **allowing processes to move (migrate) between queues** based on their observed CPU-burst behavior.

### Core Idea
* **I/O-bound / Interactive processes** (short CPU bursts) stay in **high-priority queues** for fast response times.
* **CPU-bound processes** (long CPU bursts) get **demoted** to **lower-priority queues** with larger time quanta so they don't hog the CPU from interactive users.
* **Aging (Promotion):** A process that waits too long in a lower-priority queue is **promoted** to a higher-priority queue to prevent starvation.

```mermaid
flowchart TB
    NEW[New Process] --> Q0["Queue 0 (Highest Priority)<br/>Round Robin (q = 8 ms)"]
    Q0 -->|Finishes within 8 ms| DONE[Done / I/O]
    Q0 -->|Exceeds 8 ms<br/>Demoted| Q1["Queue 1 (Medium Priority)<br/>Round Robin (q = 16 ms)"]
    Q1 -->|Finishes within 16 ms| DONE
    Q1 -->|Exceeds 16 ms<br/>Demoted| Q2["Queue 2 (Lowest Priority)<br/>FCFS"]
    Q2 -->|Waits too long<br/>Aging / Promotion| Q1
```

### The 5 Parameters That Define an MLFQ Scheduler
1. The **number of queues**.
2. The **scheduling algorithm** for each queue.
3. The method used to determine when to **upgrade (promote)** a process to a higher-priority queue (aging).
4. The method used to determine when to **demote** a process to a lower-priority queue.
5. The method used to determine **which queue a new process enters** when it first needs service (usually the highest-priority queue).

* **Advantages:** **Highly flexible**; dynamically adapts to process behavior without needing to know burst times in advance; prevents starvation via aging.
* **Disadvantages:** **Most complex** algorithm to design and tune; higher CPU overhead to manage queue migrations.

---

## 3. Master Comparison Matrix: All 7 CPU Scheduling Algorithms

| Algorithm | Preemptive? | Criteria | Starvation? | Overhead | Best Use Case |
| :--- | :---: | :--- | :---: | :---: | :--- |
| **FCFS** | No | Arrival Time ($AT$) | No | Lowest | Simple batch systems |
| **SJF** | No | Burst Time ($BT$) | Yes | Low | Batch systems where burst times are known |
| **SRTF** | Yes | Remaining Burst Time | Yes | Moderate | Minimizing average waiting time (theoretical benchmark) |
| **Priority** | Both | Process Priority | Yes *(fixed by Aging)* | Low/Mod | Real-time & OS kernel tasks |
| **Round Robin (RR)** | Yes | Arrival Time + Time Quantum ($q$) | **No** | Moderate/High | Time-sharing & interactive desktop systems |
| **Multilevel Queue (MLQ)** | Usually Yes | Fixed Queue Class | Yes *(fixed by Time-Slicing)* | Low | Systems with strictly distinct job categories |
| **Multilevel Feedback Queue (MLFQ)** | Yes | Dynamic Behavior & History | **No** *(via Aging)* | **Highest** | General-purpose modern OSes (Windows, macOS, UNIX variants) |

---

## 4. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **What is the single biggest difference between Multilevel Queue (MLQ) and Multilevel Feedback Queue (MLFQ)?**
>    * *Answer:* In **MLQ**, processes are *permanently* assigned to a single queue and cannot move. In **MLFQ**, processes can dynamically **migrate** (be demoted or promoted) between queues based on their CPU usage and waiting time.
> 2. **In an MLFQ scheduler, why do lower-priority queues typically have larger time quanta (or use FCFS) than higher-priority queues?**
>    * *Answer:* Processes that sink to lower-priority queues are **CPU-bound** jobs with long bursts. Giving them a larger time quantum reduces unnecessary context-switching overhead once they finally get the CPU.
> 3. **Which scheduling algorithms are completely immune to Starvation without needing Aging?**
>    * *Answer:* **FCFS** and **Round Robin (RR)**, because both service processes strictly in FIFO order.

---
