# Multicore Programming, Concurrency & Parallelism

> [!abstract] Chapter Overview
> Modern CPUs achieve higher performance by placing multiple computing cores on a single chip (**Multicore Systems**). To take advantage of these cores, software must be designed carefully. This chapter clarifies the difference between **Concurrency** and **Parallelism**, outlines the **5 key challenges of Multicore Programming**, distinguishes **Data vs. Task Parallelism**, and introduces **Amdahl's Law** for measuring parallel speedup.

**Previous Chapter:** [[02 - Thread Types, Multithreading Models & Thread Libraries]]

---

## 1. Concurrency vs. Parallelism

Although often used interchangeably, **Concurrency** and **Parallelism** describe two fundamentally different concepts:

* **Concurrency:** Supports **more than one task making progress** over a period of time. On a **single-core CPU**, the OS achieves concurrency by rapidly interleaving (time-slicing) threads so they *appear* to run at the same time.
* **Parallelism:** A system can perform **more than one task simultaneously** at the exact same instant. This strictly requires **multiple CPU cores** (or multiple processors).

> [!info] The Classic Distinction
> * **Concurrency** is about *dealing with* lots of things at once (structure).
> * **Parallelism** is about *doing* lots of things at once (execution).
> * *Key Rule:* You can have **concurrency without parallelism** (single-core multitasking), but true **parallelism** requires multi-core hardware.

```mermaid
flowchart TB
    subgraph CONC [Concurrency on a Single Core - Interleaved]
        direction LR
        C1[T1] --> C2[T2] --> C3[T3] --> C4[T1] --> C5[T2] --> C6[T3]
    end

    subgraph PARA [Parallelism on Dual Cores - Simultaneous]
        direction TB
        subgraph Core1 [CPU Core 1]
            direction LR
            P1A[T1] --> P1B[T3] --> P1C[T1]
        end
        subgraph Core2 [CPU Core 2]
            direction LR
            P2A[T2] --> P2B[T4] --> P2C[T2]
        end
    end
```

### Comparison Table

| Feature | Concurrency | Parallelism |
| :--- | :--- | :--- |
| **Core Requirement** | Works on a **single core** (or multiple cores) | Strictly requires **multiple cores / CPUs** |
| **Execution Style** | Tasks make progress via **interleaving** (context switching) | Tasks execute **literally at the same instant** |
| **Primary Goal** | Responsiveness & handling multiple I/O/user events | Maximizing **throughput** & computation speed |
| **Analogy** | One chef alternating between chopping veggies and stirring soup | Two chefs chopping veggies and stirring soup at the same time |

---

## 2. Multicore Programming & Its 5 Challenges

Writing programs that efficiently utilize multi-core processors is significantly harder than writing traditional single-threaded code. Programmers and OS designers face **five major challenges**:

1. **Identifying Tasks (Dividing Activities):**
   * Examining an application to find independent areas that can be separated into concurrent tasks and run in parallel on different cores.
2. **Balance:**
   * Ensuring that the divided tasks perform roughly **equal amounts of work** of equal value. If one core does $90\%$ of the work while three other cores sit idle, parallelism is wasted.
3. **Data Splitting:**
   * Just as tasks must be divided, the **data** accessed and manipulated by those tasks must also be divided cleanly to run on separate cores without constant collisions.
4. **Data Dependency:**
   * Checking if one task depends on the output of another task. If Task B needs the result of Task A, the programmer must **synchronize** their execution order so Task B waits for Task A.
5. **Testing and Debugging:**
   * When a program runs in parallel across multiple cores, there are many different execution paths and interleavings. Bugs like **race conditions** and **deadlocks** become non-deterministic and notoriously hard to reproduce and fix.

---

## 3. Types of Parallelism

In general, there are **two main types** of parallelism used in multicore programming:

```mermaid
flowchart TB
    subgraph DP [Data Parallelism]
        direction TB
        DATA[Large Array: 0..N] --> D1[Core 1: Sum 0..N/2]
        DATA --> D2[Core 2: Sum N/2+1..N]
    end

    subgraph TP [Task Parallelism]
        direction TB
        SAME[Shared / Separate Data] --> T1[Core 1: Task A - Spell Check]
        SAME --> T2[Core 2: Task B - Auto-Save]
    end
```

1. **Data Parallelism:**
   * Focuses on distributing **subsets of the same data** across multiple computing cores and performing the **same operation** on each core.
   * *Example:* Summing an array of $1,000,000$ numbers by having Core 1 sum the first half and Core 2 sum the second half simultaneously.
2. **Task Parallelism:**
   * Involves distributing **different tasks (threads)** across multiple computing cores. Each thread performs a **unique operation** (operating on either the same data or different data).
   * *Example:* In a word processor, Core 1 runs a thread for spell-checking while Core 2 runs a thread for auto-saving the document.

---

## 4. Amdahl's Law

Adding more CPU cores does **not** automatically make a program infinitely faster. **Amdahl's Law** is a formula that identifies the theoretical maximum **speedup** gained from adding additional computing cores to an application that has both **serial** (non-parallelizable) and **parallel** components.

$$\text{Speedup} \le \frac{1}{S + \frac{1 - S}{N}}$$

Where:
* $S$ = the **serial portion** of the application (a fraction between $0$ and $1$ that *must* run sequentially).
* $1 - S$ = the **parallel portion** of the application.
* $N$ = the number of **processing cores**.

> [!example] Worked Example
> Suppose an application is **$75\%$ parallel** ($1 - S = 0.75$) and **$25\%$ serial** ($S = 0.25$):
> * **With $N = 2$ cores:**
>   $$\text{Speedup} = \frac{1}{0.25 + \frac{0.75}{2}} = \frac{1}{0.25 + 0.375} = \frac{1}{0.625} = 1.6\times$$
> * **With $N = 4$ cores:**
>   $$\text{Speedup} = \frac{1}{0.25 + \frac{0.75}{4}} = \frac{1}{0.25 + 0.1875} = \frac{1}{0.4375} \approx 2.28\times$$
> * **With $N \to \infty$ (infinite cores):**
>   $$\text{Max Speedup} = \frac{1}{S} = \frac{1}{0.25} = 4\times$$
>
> **Key Takeaway:** The **serial portion ($S$)** has a disproportionate, hard-capping effect on performance. Even with $1,000$ cores, this program can never run more than $4\times$ faster!

---

## 5. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **Can a single-core CPU support concurrency? Can it support parallelism?**
>    * *Answer:* Yes to **concurrency** (by rapidly time-slicing/interleaving threads). No to **parallelism**, which strictly requires multiple physical cores to execute instructions at the exact same instant.
> 2. **What is the difference between Data Parallelism and Task Parallelism?**
>    * *Answer:* **Data Parallelism** runs the *same operation* on different chunks of data across cores. **Task Parallelism** runs *different operations (tasks)* across cores on the same or different data.
> 3. **According to Amdahl's Law, if $10\%$ of a program is strictly serial ($S = 0.10$), what is the absolute maximum speedup achievable regardless of how many CPU cores you add?**
>    * *Answer:* $\text{Max Speedup} = \frac{1}{S} = \frac{1}{0.10} = 10\times$.

---
