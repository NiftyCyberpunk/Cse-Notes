# Priority Scheduling & Round Robin (RR)

> [!abstract] Chapter Overview
> While FCFS and SJF focus strictly on arrival order or burst length, real-world operating systems need to distinguish **important** tasks from background tasks and ensure **fair interactivity** for all users. This chapter covers **Priority Scheduling** (including Starvation and Aging) and **Round Robin (RR)** scheduling, traced on the same 4-process dataset from Chapter 2.

**Previous Chapter:** [[02 - Basic Scheduling Algorithms - FCFS, SJF & SRTF]]

---

## 1. Priority Scheduling

In **Priority Scheduling**, a numerical **priority** is associated with each process, and the CPU is allocated to the ready process with the **highest priority**. (Equal-priority processes are scheduled in **FCFS** order).

> [!info] Priority Numbering Convention
> There is no universal standard for whether a low number means high priority or low priority—**always check the problem statement**.
> * In **Linux/UNIX** (nice values) and most OS textbooks: **Lower number = Higher priority** (e.g., Priority `1` is higher than Priority `5`).
> * In **Windows**: Higher number = Higher priority.

### Two Modes of Priority Scheduling
1. **Non-Preemptive Priority:** Once the highest-priority process gets the CPU, it runs to completion even if a higher-priority process arrives later.
2. **Preemptive Priority:** If a newly arrived process has a *higher* priority than the currently running process, the OS **immediately preempts** the running process.

*(Note: **SJF** is actually a special case of Priority Scheduling where the priority is the inverse of the predicted next CPU burst!)*

### Worked Trace (Non-Preemptive Priority)
Using our shared dataset (where **lower number = higher priority**):

| Process | $AT$ | $BT$ | Priority |
| :--- | :---: | :---: | :---: |
| $P_1$ | $0$ | $8$ | $3$ |
| $P_2$ | $1$ | $4$ | $1$ *(Highest)* |
| $P_3$ | $2$ | $9$ | $4$ *(Lowest)* |
| $P_4$ | $3$ | $5$ | $2$ |

1. $t = 0$: Only $P_1$ has arrived $\implies P_1$ runs $0 \to 8$.
2. $t = 8$: Ready queue has $P_2(\text{Pri } 1)$, $P_3(\text{Pri } 4)$, $P_4(\text{Pri } 2)$. Highest is $P_2 \implies P_2$ runs $8 \to 12$.
3. $t = 12$: Ready queue has $P_3(\text{Pri } 4)$, $P_4(\text{Pri } 2)$. Highest is $P_4 \implies P_4$ runs $12 \to 17$.
4. $t = 17$: Only $P_3$ remains $\implies P_3$ runs $17 \to 26$.

**Gantt Chart:**
```
|    P1    |  P2  |   P4   |     P3     |
0          8      12       17           26
```

| Process | $AT$ | $BT$ | $CT$ | $TAT = CT - AT$ | $WT = TAT - BT$ | $RT$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| $P_1$ | $0$ | $8$ | $8$ | $8$ | $0$ | $0$ |
| $P_2$ | $1$ | $4$ | $12$ | $11$ | $7$ | $7$ |
| $P_3$ | $2$ | $9$ | $26$ | $24$ | $15$ | $15$ |
| $P_4$ | $3$ | $5$ | $17$ | $14$ | $9$ | $9$ |

* **Average Turnaround Time:** $\frac{8 + 11 + 24 + 14}{4} = \mathbf{14.25}$
* **Average Waiting Time:** $\frac{0 + 7 + 15 + 9}{4} = \mathbf{7.75}$

### Major Problem: Starvation (Indefinite Blocking) & Its Solution: Aging

> [!warning] Starvation (Indefinite Blocking)
> In a heavily loaded system, a steady stream of high-priority processes can prevent a **low-priority process** from *ever* getting the CPU.

* **Solution — Aging:** A technique of **gradually increasing the priority** of processes that wait in the Ready Queue for a long time.
  * *Example:* If priorities range from `127` (lowest) to `0` (highest), the OS could decrease a waiting process's priority number by `1` every $15$ minutes. Eventually, even the lowest-priority process reaches priority `0` and is guaranteed to execute.

---

## 2. Round Robin (RR) Scheduling

**Round Robin (RR)** is designed specifically for **time-sharing and interactive systems**. It is similar to FCFS, but **preemption** is added to switch between processes.

* **How it works:**
  1. A small, fixed unit of time called a **Time Quantum ($q$)** (typically $10\text{–}100\text{ ms}$) is defined.
  2. The Ready Queue is treated as a **circular FIFO queue**.
  3. The scheduler picks the first process, sets a timer for $q$ units, and dispatches it.
  4. If the process finishes before $q$ expires, it releases the CPU voluntarily.
  5. If it is still running when $q$ expires, a **timer interrupt** preempts it, and the process is placed at the **tail** of the Ready Queue.

### Worked Trace (Round Robin, Time Quantum $q = 4$)
Using our shared dataset: $P_1(0, 8)$, $P_2(1, 4)$, $P_3(2, 9)$, $P_4(3, 5)$.

1. $t = 0 \to 4$: $P_1$ runs for $4$ (rem $4$). Meanwhile $P_2, P_3, P_4$ arrive. Queue becomes: `[P2, P3, P4, P1]`.
2. $t = 4 \to 8$: $P_2$ runs for $4$ (rem $0$, **done**). Queue: `[P3, P4, P1]`.
3. $t = 8 \to 12$: $P_3$ runs for $4$ (rem $5$). Queue: `[P4, P1, P3]`.
4. $t = 12 \to 16$: $P_4$ runs for $4$ (rem $1$). Queue: `[P1, P3, P4]`.
5. $t = 16 \to 20$: $P_1$ runs for $4$ (rem $0$, **done**). Queue: `[P3, P4]`.
6. $t = 20 \to 24$: $P_3$ runs for $4$ (rem $1$). Queue: `[P4, P3]`.
7. $t = 24 \to 25$: $P_4$ runs for $1$ (rem $0$, **done**). Queue: `[P3]`.
8. $t = 25 \to 26$: $P_3$ runs for $1$ (rem $0$, **done**).

**Gantt Chart:**
```
|  P1  |  P2  |  P3  |  P4  |  P1  |  P3  |P4|P3|
0      4      8      12     16     20     24 25 26
```

| Process | $AT$ | $BT$ | $CT$ | $TAT = CT - AT$ | $WT = TAT - BT$ | $RT = \text{First CPU} - AT$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| $P_1$ | $0$ | $8$ | $20$ | $20$ | $12$ | $0 - 0 = 0$ |
| $P_2$ | $1$ | $4$ | $8$ | $7$ | $3$ | $4 - 1 = 3$ |
| $P_3$ | $2$ | $9$ | $26$ | $24$ | $15$ | $8 - 2 = 6$ |
| $P_4$ | $3$ | $5$ | $25$ | $22$ | $17$ | $12 - 3 = 9$ |

* **Average Turnaround Time:** $\frac{20 + 7 + 24 + 22}{4} = \mathbf{18.25}$
* **Average Waiting Time:** $\frac{12 + 3 + 15 + 17}{4} = \mathbf{11.75}$
* **Average Response Time:** $\frac{0 + 3 + 6 + 9}{4} = \mathbf{4.50}$

### Tuning the Time Quantum ($q$)
The performance of Round Robin depends heavily on the size of $q$:
* **If $q$ is too large ($q \to \infty$):** Round Robin degenerates into **FCFS** (poor response time).
* **If $q$ is too small ($q \to 0$):** Too many **context switches** occur, wasting CPU time on pure overhead (sometimes called *processor sharing* in theory, but thrashing in practice).
* **Rule of Thumb:** $80\%$ of CPU bursts should be **shorter** than the time quantum $q$, and $q$ should be significantly larger than the context-switch time.

* **Advantages:** **Zero starvation** (every process gets a fair share of CPU); **excellent Response Time** for interactive users.
* **Disadvantages:** Higher average Turnaround Time and Waiting Time than SJF/SRTF; sensitive to time-quantum selection.

---

## 3. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **How does "Aging" prevent Starvation in Priority Scheduling?**
>    * *Answer:* Aging gradually boosts the priority of a process the longer it waits in the Ready Queue. Eventually, its priority becomes high enough to beat newly arriving processes, guaranteeing it gets CPU time.
> 2. **What happens to Round Robin scheduling if the Time Quantum ($q$) is made extremely large?**
>    * *Answer:* Every process will finish its CPU burst before its quantum expires, so Round Robin behaves identically to **First Come First Serve (FCFS)**.
> 3. **Why is Round Robin preferred for interactive desktop/time-sharing systems even though its Average Waiting Time is worse than SJF?**
>    * *Answer:* Because interactive users care most about **Response Time** (how quickly the system reacts to a click or keystroke) and **fairness** (no starvation), both of which Round Robin excels at.

---

**Next Chapter:** [[04 - Multilevel Queues & Algorithm Comparison]]