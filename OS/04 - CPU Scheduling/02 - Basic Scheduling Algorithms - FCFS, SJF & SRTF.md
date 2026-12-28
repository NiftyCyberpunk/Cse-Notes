# Basic Scheduling Algorithms: FCFS, SJF & SRTF

> [!abstract] Chapter Overview
> This chapter introduces the first three foundational CPU scheduling algorithms: **First Come First Serve (FCFS)**, **Shortest Job First (SJF)**, and **Shortest Remaining Time First (SRTF)**. To make their differences crystal clear, we trace all three algorithms on the **exact same sample process table** and compare their Gantt charts and performance metrics.

**Previous Chapter:** [[01 - CPU Scheduling Fundamentals, Metrics & Gantt Charts]]

---

## Shared Running Example (Process Table)

We will use the following 4 processes throughout this chapter (and carry them into Chapter 3):

| Process | Arrival Time ($AT$) | Burst Time ($BT$) |
| :---: | :---: | :---: |
| $P_1$ | $0$ | $8$ |
| $P_2$ | $1$ | $4$ |
| $P_3$ | $2$ | $9$ |
| $P_4$ | $3$ | $5$ |

---

## 1. First Come First Serve (FCFS)

**FCFS** is the simplest CPU scheduling algorithm: the process that requests the CPU first is allocated the CPU first. It is implemented using a standard **FIFO (First-In, First-Out) queue**.

* **Type:** Strictly **Non-Preemptive**.
* **Criteria:** Arrival Time ($AT$). (Tie-breaker: smaller Process ID).

### Worked Trace (FCFS)
Processes execute strictly in arrival order: $P_1 \to P_2 \to P_3 \to P_4$.

**Gantt Chart:**
```text
|    P1    |  P2  |     P3     |   P4   |
0          8      12           21       26
```

| Process | $AT$ | $BT$ | $CT$ | $TAT = CT - AT$ | $WT = TAT - BT$ | $RT$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $P_1$ | $0$ | $8$ | $8$ | $8$ | $0$ | $0$ |
| $P_2$ | $1$ | $4$ | $12$ | $11$ | $7$ | $7$ |
| $P_3$ | $2$ | $9$ | $21$ | $19$ | $10$ | $10$ |
| $P_4$ | $3$ | $5$ | $26$ | $23$ | $18$ | $18$ |

* **Average Turnaround Time:** $\frac{8 + 11 + 19 + 23}{4} = \mathbf{15.25}$
* **Average Waiting Time:** $\frac{0 + 7 + 10 + 18}{4} = \mathbf{8.75}$

### The Convoy Effect
> [!warning] Major Flaw: Convoy Effect
> If a **single long CPU-bound process** arrives first, all shorter I/O-bound processes get stuck waiting behind it in the Ready Queue. This drastically increases average waiting time and leaves I/O devices idle—just like fast cars stuck behind a slow truck on a one-lane road.

* **Advantages:** Simple to understand and implement; **no starvation** (every process eventually gets the CPU).
* **Disadvantages:** High average waiting time; suffers from the **Convoy Effect**; terrible for interactive/time-sharing systems.

---

## 2. Shortest Job First (SJF — Non-Preemptive)

**SJF** associates with each process the length of its **next CPU burst**. When the CPU is available, it is assigned to the ready process that has the **smallest next CPU burst**.

* **Type:** **Non-Preemptive** (once a process starts, it runs to completion).
* **Criteria:** Burst Time ($BT$). (Tie-breaker: FCFS / earlier Arrival Time).

### Worked Trace (SJF)
1. At $t = 0$: Only $P_1$ has arrived $\implies P_1$ runs from $0 \to 8$.
2. At $t = 8$: $P_2(4)$, $P_3(9)$, and $P_4(5)$ are in the Ready Queue. Shortest is $P_2(4) \implies P_2$ runs from $8 \to 12$.
3. At $t = 12$: $P_3(9)$ and $P_4(5)$ remain. Shortest is $P_4(5) \implies P_4$ runs from $12 \to 17$.
4. At $t = 17$: Only $P_3(9)$ remains $\implies P_3$ runs from $17 \to 26$.

**Gantt Chart:**
```text
|    P1    |  P2  |   P4   |     P3     |
0          8      12       17           26
```

| Process | $AT$ | $BT$ | $CT$ | $TAT = CT - AT$ | $WT = TAT - BT$ | $RT$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $P_1$ | $0$ | $8$ | $8$ | $8$ | $0$ | $0$ |
| $P_2$ | $1$ | $4$ | $12$ | $11$ | $7$ | $7$ |
| $P_3$ | $2$ | $9$ | $26$ | $24$ | $15$ | $15$ |
| $P_4$ | $3$ | $5$ | $17$ | $14$ | $9$ | $9$ |

* **Average Turnaround Time:** $\frac{8 + 11 + 24 + 14}{4} = \mathbf{14.25}$
* **Average Waiting Time:** $\frac{0 + 7 + 15 + 9}{4} = \mathbf{7.75}$

### Practical Challenge: Predicting the Next CPU Burst
In real operating systems, **we cannot know the exact length of a future CPU burst in advance**. Instead, the OS *predicts* it using **Exponential Averaging** of previous bursts:

$$\tau_{n+1} = \alpha t_n + (1 - \alpha)\tau_n$$

Where:
* $t_n$ = actual length of the $n^{\text{th}}$ CPU burst.
* $\tau_{n+1}$ = predicted value for the next CPU burst.
* $\alpha$ = smoothing factor ($0 \le \alpha \le 1$, commonly $\alpha = 0.5$ to weigh recent history and past history equally).

* **Advantages:** Provably **optimal** for minimizing average waiting time among non-preemptive algorithms; eliminates the Convoy Effect.
* **Disadvantages:** **Starvation** (long processes may wait forever if short processes keep arriving); impossible to know exact future burst times.

---

## 3. Shortest Remaining Time First (SRTF — Preemptive SJF)

**SRTF** is the **preemptive version of SJF**. Whenever a new process arrives in the Ready Queue, the OS compares its burst time against the **remaining burst time** of the currently running process. If the new process is shorter, the OS **preempts** the running process immediately.

* **Type:** **Preemptive**.
* **Criteria:** Remaining Burst Time. (Tie-breaker: FCFS / earlier Arrival Time).

### Worked Trace (SRTF)
1. $t = 0$: Only $P_1$ (rem $8$) is ready $\implies P_1$ starts.
2. $t = 1$: $P_2$ (rem $4$) arrives. $P_1$ has rem $7$. Since $4 < 7$, **$P_1$ is preempted** and $P_2$ runs.
3. $t = 2$: $P_3$ (rem $9$) arrives. $P_2$ has rem $3$. $P_2$ continues.
4. $t = 3$: $P_4$ (rem $5$) arrives. $P_2$ has rem $2$. $P_2$ continues until it finishes at $t = 5$.
5. $t = 5$: Ready queue has $P_1(7)$, $P_3(9)$, $P_4(5)$. Shortest is $P_4(5) \implies P_4$ runs $5 \to 10$.
6. $t = 10$: Ready queue has $P_1(7)$, $P_3(9)$. Shortest is $P_1(7) \implies P_1$ runs $10 \to 17$.
7. $t = 17$: Only $P_3(9)$ remains $\implies P_3$ runs $17 \to 26$.

**Gantt Chart:**
```text
| P1 |  P2  |   P4   |    P1    |     P3     |
0    1      5        10         17           26
```

| Process | $AT$ | $BT$ | $CT$ | $TAT = CT - AT$ | $WT = TAT - BT$ | $RT = \text{First CPU} - AT$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $P_1$ | $0$ | $8$ | $17$ | $17$ | $9$ | $0 - 0 = 0$ |
| $P_2$ | $1$ | $4$ | $5$ | $4$ | $0$ | $1 - 1 = 0$ |
| $P_3$ | $2$ | $9$ | $26$ | $24$ | $15$ | $17 - 2 = 15$ |
| $P_4$ | $3$ | $5$ | $10$ | $7$ | $2$ | $5 - 3 = 2$ |

* **Average Turnaround Time:** $\frac{17 + 4 + 24 + 7}{4} = \mathbf{13.00}$
* **Average Waiting Time:** $\frac{9 + 0 + 15 + 2}{4} = \mathbf{6.50}$
* **Average Response Time:** $\frac{0 + 0 + 15 + 2}{4} = \mathbf{4.25}$

* **Advantages:** Gives the **absolute minimum average waiting time** of any scheduling algorithm; very fast response for short jobs.
* **Disadvantages:** Higher context-switching overhead than SJF; **severe starvation** risk for long CPU-bound processes.

---

## 4. Side-by-Side Comparison (Same Dataset)

| Algorithm | Preemptive? | Avg. TAT | Avg. WT | Starvation? | Key Trade-off |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **FCFS** | No | $15.25$ | $8.75$ | No | Simple, but suffers from **Convoy Effect** |
| **SJF** | No | $14.25$ | $7.75$ | Yes | Optimal non-preemptive WT, but needs burst prediction |
| **SRTF** | Yes | **$13.00$** | **$6.50$** | Yes | Best overall WT, but higher context-switch overhead |

---

## 5. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **Why does FCFS suffer from the Convoy Effect?**
>    * *Answer:* Because FCFS is non-preemptive and ignores burst times. A single long CPU-bound process arriving first forces all shorter processes behind it to wait until it finishes, inflating average waiting time.
> 2. **Why is SJF considered "theoretically optimal" yet rarely used in its pure form for short-term CPU scheduling?**
>    * *Answer:* It minimizes average waiting time, **but** the OS cannot know the exact duration of a process's future CPU burst in advance—it can only estimate it using historical exponential averaging.
> 3. **In SRTF, notice that $P_1$'s Response Time is $0$, yet its Waiting Time is $9$. Why?**
>    * *Answer:* $P_1$ got the CPU immediately at $t = 0$ ($RT = 0$), but was preempted at $t = 1$ by $P_2$ and had to wait in the Ready Queue from $t = 1$ to $t = 10$ ($9$ units of waiting time) before resuming.

---

**Next Chapter:** [[03 - Priority Scheduling & Round Robin (RR)]]