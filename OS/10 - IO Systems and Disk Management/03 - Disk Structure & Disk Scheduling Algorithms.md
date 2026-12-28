# Disk Structure & Disk Scheduling Algorithms

> [!abstract] Chapter Overview
> Traditional Hard Disk Drives (HDDs) are mechanical devices with spinning magnetic platters and moving read/write arms. Because physical arm movement is **millions of times slower** than CPU operations, the Operating System uses **Disk Scheduling Algorithms** to order pending I/O requests and minimize total head movement. This chapter covers **Disk Structure**, **Disk Access Time**, and worked traces of all **6 classic Disk Scheduling Algorithms**.

**Previous Chapter:** [[02 - Kernel IO Subsystem (Buffering, Caching & Spooling)]]

---

## 1. Physical Disk Structure

A magnetic Hard Disk Drive (HDD) consists of several circular **Platters** stacked on a rotating spindle:
* **Surface:** Each platter has two flat magnetic surfaces (top and bottom), each with its own **Read/Write Head**.
* **Track:** Each surface is divided into concentric circular rings called **Tracks**.
* **Sector:** Each track is divided into fixed-size arcs called **Sectors** (typically $512\text{ bytes}$ or $4\text{ KB}$)—the smallest unit of physical transfer.
* **Cylinder:** The set of all tracks that lie at the **exact same arm position** across all platter surfaces (forming a vertical cylinder). Moving between tracks in the *same* cylinder requires **zero head movement**!

### Logical Block Addressing (LBA)
Modern drives hide this complex `(Cylinder, Head, Sector)` geometry from the OS. Instead, the disk is presented as a simple **1D array of Logical Blocks** numbered $0, 1, 2, \dots, N-1$. The drive's onboard controller automatically maps each LBA to its physical sector.

### Disk Access Time Formula
The total time required to read or write a disk block has **three components**:

$$\text{Disk Access Time} = \text{Seek Time} + \text{Rotational Latency} + \text{Transfer Time}$$

1. **Seek Time:** Time for the disk arm to move the read/write head to the target **cylinder/track**. *(The largest and most expensive bottleneck—typically $3\text{–}10\text{ ms}$).*
2. **Rotational Latency:** Time waiting for the spinning platter to rotate the desired **sector** under the read/write head.
   $$\text{Average Rotational Latency} = \frac{1}{2} \times \text{Time for 1 Full Rotation} = \frac{1}{2} \times \frac{60}{\text{RPM}}\text{ seconds}$$
3. **Transfer Time:** Time to actually read/write the bytes as the sector passes under the head.

> [!info] What About SSDs (NVMe / Flash)?
> Solid-State Drives (SSDs) have **no moving parts**—meaning **Seek Time = 0** and **Rotational Latency = 0**. Because random access is just as fast as sequential access, traditional head-movement schedulers (like SCAN/SSTF) are unnecessary; modern OSes use simple FIFO/NOOP or multi-queue (`blk-mq`) schedulers for SSDs.

---

## Shared Request Queue (For Worked Traces)

To compare all 6 Disk Scheduling Algorithms fairly, we trace every algorithm on the **exact same disk queue**:
* **Disk Cylinders:** `0` to `199` ($200$ cylinders)
* **Request Queue:** `98, 183, 37, 122, 14, 124, 65, 67`
* **Initial Head Position:** **`53`**
* **Initial Direction (for SCAN/LOOK):** Moving **toward `199`** (increasing cylinder numbers)

---

## 2. Disk Scheduling Algorithms

### 2.1 FCFS (First-Come, First-Served)
* **Rule:** Services requests in the **exact order they arrive** in the queue.
* **Service Order:** `53 → 98 → 183 → 37 → 122 → 14 → 124 → 65 → 67`
* **Head Movement Calculation:**
  $$|98-53| + |183-98| + |37-183| + |122-37| + |14-122| + |124-14| + |65-124| + |67-65|$$
  $$= 45 + 85 + 146 + 85 + 108 + 110 + 59 + 2 = \mathbf{640\text{ cylinders}}$$
* **Pros:** Fair, simple, zero starvation.
* **Cons:** **Wild back-and-forth head swings**—very poor performance.

---

### 2.2 SSTF (Shortest Seek Time First)
* **Rule:** Always selects the pending request **closest to the current head position** (minimizing immediate seek time).
* **Service Order:** `53 → 65 → 67 → 37 → 14 → 98 → 122 → 124 → 183`
* **Head Movement Calculation:**
  $$|65-53| + |67-65| + |37-67| + |14-37| + |98-14| + |122-98| + |124-122| + |183-124|$$
  $$= 12 + 2 + 30 + 23 + 84 + 24 + 2 + 59 = \mathbf{236\text{ cylinders}}$$
* **Pros:** Dramatically reduces total head movement compared to FCFS.
* **Cons:** **Starvation!** If new requests keep arriving near the middle of the disk, requests at the far edges (`0` or `199`) may wait forever.

---

### 2.3 SCAN (Elevator Algorithm)
* **Rule:** The disk arm starts at one end and moves continuously toward the other end, servicing requests along the way **all the way to the physical boundary (`199`)**. Only after hitting the end does it **reverse direction** and service requests on the way back.
* **Service Order:** `53 → 65 → 67 → 98 → 122 → 124 → 183 → 199 → 37 → 14`
* **Head Movement Calculation:**
  $$(199 - 53) + (199 - 14) = 146 + 185 = \mathbf{331\text{ cylinders}}$$
* **Pros:** High throughput, **no starvation**.
* **Cons:** **Unfair wait times**—requests just behind the head must wait for a full sweep to the end and back, while requests at the middle get visited twice as often as the edges.

---

### 2.4 C-SCAN (Circular SCAN)
* **Rule:** Like SCAN, moves toward `199` servicing requests. Upon reaching `199`, it **immediately jumps back to `0` WITHOUT servicing any requests on the return trip**, then starts sweeping toward `199` again.
* **Service Order:** `53 → 65 → 67 → 98 → 122 → 124 → 183 → 199 → 0 → 14 → 37`
* **Head Movement Calculation:**
  $$(199 - 53) + (199 - 0) + (37 - 0) = 146 + 199 + 37 = \mathbf{382\text{ cylinders}}$$
* **Pros:** Provides a **much more uniform wait time** than SCAN (treats cylinders as a circular list).
* **Cons:** Wastes movement going all the way to the physical boundaries (`199` and `0`) even if no requests exist there.

---

### 2.5 LOOK & C-LOOK *(Practical Improvements)*
In practice, SCAN and C-SCAN waste time traveling all the way to empty boundaries (`0` and `199`). **LOOK** and **C-LOOK** "look" ahead in the queue and **stop at the last actual request** in each direction before reversing or jumping!

#### LOOK
* **Service Order:** `53 → 65 → 67 → 98 → 122 → 124 → 183 → 37 → 14`
* **Head Movement Calculation:**
  $$(183 - 53) + (183 - 14) = 130 + 169 = \mathbf{299\text{ cylinders}}$$

#### C-LOOK
* **Service Order:** `53 → 65 → 67 → 98 → 122 → 124 → 183 → 14 → 37`
* **Head Movement Calculation:**
  $$(183 - 53) + (183 - 14) + (37 - 14) = 130 + 169 + 23 = \mathbf{322\text{ cylinders}}$$

---

## 3. Master Comparison: Disk Scheduling Algorithms

| Algorithm | Total Head Movement *(Shared Trace)* | Starvation Possible? | Wait-Time Variance | Key Trade-Off |
| :--- | :---: | :---: | :---: | :--- |
| **FCFS** | `640` *(Worst)* | No | Low | Fair, but terrible seek performance |
| **SSTF** | `236` *(Lowest)* | **Yes** | **High** | Great throughput, but starves distant cylinders |
| **SCAN** | `331` | No | Moderate | No starvation, but wastes movement at boundaries |
| **C-SCAN** | `382` | No | **Lowest (Uniform)** | Very fair wait times, wastes movement at boundaries |
| **LOOK** | `299` | No | Moderate | Smarter SCAN—reverses at the last actual request |
| **C-LOOK** | `322` | No | **Lowest (Uniform)** | **Best overall balance** of speed, fairness, and efficiency |

---

## 4. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **Which component of Disk Access Time do Disk Scheduling Algorithms aim to minimize?**
>    * *Answer:* **Seek Time** (the mechanical movement of the read/write arm across cylinders), because it is the slowest and most variable part of HDD access.
> 2. **What is the exact difference between SCAN and LOOK?**
>    * *Answer:* **SCAN** always travels all the way to the physical ends of the disk (`0` and `199`) before reversing direction, even if there are no requests there. **LOOK** reverses immediately after servicing the last actual request in its current direction.
> 3. **Why is SSTF not ideal for a heavily loaded multi-user server despite having the lowest head movement?**
>    * *Answer:* Because **SSTF can cause starvation**—if a steady stream of requests keeps arriving near the current head position, requests located on far-away cylinders may never be serviced.

---

**Next Chapter:** [[04 - Disk Management & RAID Levels]]