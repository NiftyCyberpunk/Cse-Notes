# I/O Hardware, Drivers & Data Transfer Modes

> [!abstract] Chapter Overview
> Computers interact with a massive variety of peripheral devices—keyboards, mice, SSDs, GPUs, and network cards—each with wildly different speeds, protocols, and data formats. The **I/O Subsystem** hides this hardware diversity behind a clean, uniform interface. This chapter covers **I/O Hardware**, **Device Controllers & Drivers**, and the three fundamental **I/O Data Transfer Modes**: **Programmed I/O**, **Interrupt-Driven I/O**, and **Direct Memory Access (DMA)**.

---

## 1. Introduction to I/O Systems

The OS I/O subsystem has two primary goals:
1. **Device Independence (Uniformity):** Applications should be able to read/write files or streams without needing to know whether the underlying hardware is a USB stick, an NVMe SSD, or a network socket.
2. **Efficiency:** I/O devices are orders of magnitude slower than the CPU, so the OS must minimize CPU idle time during data transfers.

### Device Categories
* **Block Devices:** Store and transfer data in fixed-size blocks (e.g., $512\text{ B}$ or $4\text{ KB}$) with random access (`read`, `write`, `seek`). *Examples: HDDs, SSDs, USB drives.*
* **Character Devices:** Deliver or accept a stream of characters/bytes without block structure or seeking (`get`, `put`). *Examples: Keyboards, mice, serial ports.*
* **Network Devices:** Communicate via packets using a specialized **Socket Interface** (`socket`, `bind`, `connect`, `send`, `recv`). *Examples: Ethernet, Wi-Fi adapters.*

---

## 2. I/O Hardware, Device Controllers & Drivers

### 2.1 I/O Hardware & Communication
Devices connect to the computer via **Ports** (connection points) and **Buses** (shared sets of wires carrying data, addresses, and control signals—such as **PCIe**, **USB**, and **SATA**).

The CPU communicates with hardware registers in one of two ways:
* **Port-Mapped I/O (Isolated I/O):** Uses special CPU instructions (e.g., `IN`, `OUT` on x86) to read/write dedicated I/O port addresses separate from RAM.
* **Memory-Mapped I/O (MMIO):** Device controller registers are mapped directly into the standard physical RAM address space. The CPU uses normal `LOAD`/`STORE` instructions to control the device *(used heavily for GPUs and modern PCIe devices)*.

### 2.2 Device Controllers (Hardware)
A **Device Controller** (or Host Adapter) is the electronic circuit board that operates a port, bus, or device. It acts as the bridge between the CPU and the physical device, containing **four key registers**:
1. **Status Register:** Tells the CPU whether the device is `busy`, `ready`, or has encountered an `error`.
2. **Control Register:** Written by the CPU to issue commands (e.g., "start read", "eject", "change mode").
3. **Data-In Register:** Read by the CPU to receive input from the device.
4. **Data-Out Register:** Written by the CPU to send output to the device.

### 2.3 Device Drivers (Software)
A **Device Driver** is a kernel-level software module written specifically for a particular device controller.
* **Role:** Translates generic OS I/O requests (e.g., `read(block 5)`) into the exact sequence of low-level register reads/writes required by that specific hardware controller.
* **Benefit:** Adding a new piece of hardware only requires installing its **Device Driver**—the core OS kernel never needs to be rewritten.

```mermaid
flowchart TB
    APP[User Application<br/><i>read / write syscalls</i>] --> KIO[Kernel I/O Subsystem<br/><i>Buffering, Caching, Scheduling</i>]
    KIO --> DRV[Device Driver<br/><i>Hardware-Specific Software</i>]
    DRV --> CTRL[Device Controller<br/><i>Hardware Registers: Status, Control, Data</i>]
    CTRL --> DEV[Physical I/O Device<br/><i>SSD, Keyboard, NIC</i>]
```

---

## 3. Data Transfer Mechanisms

How does data actually move between a Device Controller and Main Memory (RAM)? There are **three evolutionary mechanisms**:

### 3.1 Programmed I/O (Polling / Busy-Waiting)
* **How It Works:** The CPU issues an I/O command and then repeatedly checks the controller's **Status Register** in a tight `while (busy)` loop until the device is ready, transferring data **one byte/word at a time**.
* **Pros:** Extremely simple hardware; fast if the device is almost always ready immediately.
* **Cons:** **Wastes massive CPU cycles** (busy-waiting) if the device is slow.

### 3.2 Interrupt-Driven I/O
* **How It Works:**
  1. The CPU issues an I/O command to the controller and **immediately switches to another ready process** (no busy-waiting!).
  2. When the device finishes, the controller asserts an electrical signal on the CPU's **Interrupt Request Line (IRQ)**.
  3. The CPU pauses its current work, looks up the handler address in the **Interrupt Vector Table**, and executes the **Interrupt Service Routine (ISR)** to transfer the data.
* **Pros:** Eliminates busy-waiting; CPU stays productive while slow devices work.
* **Cons:** Still requires the CPU to handle an interrupt and copy data **for every single byte or word**—creating huge interrupt overhead for high-speed bulk transfers (like reading a $1\text{ GB}$ file from an SSD).

### 3.3 Direct Memory Access (DMA)
To offload bulk data transfers from the CPU completely, systems use a specialized hardware chip called a **DMA Controller**.

* **How It Works:**
  1. The CPU programs the DMA controller with **3 pieces of info**: **Source address**, **Destination address (in RAM)**, and **Byte Count**—then goes back to running other processes.
  2. The DMA controller takes control of the memory bus and transfers the **entire block of data directly between the Device Controller and RAM** without any CPU involvement.
  3. Only when the **entire transfer is 100% finished** does the DMA controller send **one single interrupt** to the CPU!

```mermaid
flowchart LR
    CPU[CPU] -->|1. Setup: Src, Dest, Count| DMA[DMA Controller]
    DMA <-->|2. Direct Bulk Data Transfer<br/>Cycle Stealing| RAM[Main Memory / RAM]
    DMA <-->|2. Data| DEV[Device Controller]
    DMA -.->|3. Single Interrupt<br/>When Complete| CPU
```

> [!info] DMA Bus Modes
> * **Cycle Stealing:** The DMA controller "steals" one memory bus cycle at a time from the CPU to transfer a word, slightly slowing down the CPU but keeping it running concurrently.
> * **Burst Mode:** The DMA controller locks the memory bus until an entire block is transferred (fastest for I/O, temporarily pauses CPU memory access).

---

## 4. Master Comparison: I/O Data Transfer Modes

| Feature | Programmed I/O (Polling) | Interrupt-Driven I/O | Direct Memory Access (DMA) |
| :--- | :---: | :---: | :---: |
| **CPU Involvement** | **100%** (Busy-waits + copies every byte) | **Moderate** (Copies every byte on interrupt) | **Minimal** (Only setup + 1 final interrupt) |
| **Data Transfer Path** | Device $\leftrightarrow$ **CPU** $\leftrightarrow$ RAM | Device $\leftrightarrow$ **CPU** $\leftrightarrow$ RAM | Device $\leftrightarrow$ **RAM directly** |
| **Interrupt Frequency** | None | **High** (Every byte/word) | **Very Low** (Once per entire block) |
| **Hardware Cost** | Lowest | Moderate | Highest (requires DMA controller) |
| **Best Use Case** | Ultra-fast, simple embedded sensors | Slow character devices (Keyboards, Mice) | High-speed bulk transfers (SSDs, HDDs, GPUs, NICs) |

---

## 5. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **What is the difference between a Device Controller and a Device Driver?**
>    * *Answer:* A **Device Controller** is the **hardware** electronics (with Status/Control/Data registers) that directly operates the physical device. A **Device Driver** is the **kernel software** that translates generic OS commands into the specific register operations understood by that controller.
> 2. **Why is Interrupt-Driven I/O inefficient for reading a large $500\text{ MB}$ file from an SSD?**
>    * *Answer:* Because Interrupt-Driven I/O triggers a CPU interrupt and forces the CPU to copy data for every small chunk (byte/word). Millions of interrupts would overwhelm the CPU. **DMA** solves this by transferring entire blocks directly to RAM and interrupting the CPU only once at the end.
> 3. **What is "Cycle Stealing" in DMA?**
>    * *Answer:* When the DMA controller temporarily borrows a single memory bus cycle from the CPU to transfer a word directly to/from RAM, allowing both the CPU and DMA to share the bus concurrently.

---

**Next Chapter:** [[02 - Kernel IO Subsystem (Buffering, Caching & Spooling)]]