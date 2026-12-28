# Execution Modes, System Calls, Interrupts & Booting

> [!abstract] Chapter Overview
> To protect the hardware from buggy or malicious user programs, modern CPUs and operating systems work together using **dual-mode execution**. This chapter explains how the OS switches between **User Mode** and **Kernel Mode**, how applications request services via **System Calls**, how the CPU handles **Interrupts and Traps**, and how the entire system starts up during the **Booting Process**.

**Previous Chapter:** [[03 - OS Components, Kernel & Structures]]

---

## 1. User Mode and Kernel Mode (Dual-Mode Operation)

To ensure that a faulty application cannot overwrite the OS or take control of hardware devices, the CPU hardware supports at least two distinct modes of execution, tracked by a hardware **Mode Bit**:

* **User Mode (`Mode Bit = 1`):**
  * Normal applications (browsers, games, compilers) run here.
  * Programs have **restricted access** to memory and cannot execute hardware-control instructions directly.
  * If a user program crashes, only that process terminates; the OS remains safe.
* **Kernel Mode (`Mode Bit = 0`):** *(Also called Supervisor Mode, System Mode, or Privileged Mode)*
  * The [[03 - OS Components, Kernel & Structures|Kernel]] and core OS routines run here.
  * Has **unrestricted access** to all CPU instructions, RAM, and I/O hardware.
  * **Privileged Instructions** (e.g., halting the CPU, modifying memory-management registers, disabling interrupts, direct I/O access) can *only* be executed in Kernel Mode. Attempting to run them in User Mode triggers a hardware trap to the OS.

```mermaid
sequenceDiagram
    participant U as User Process (Mode Bit = 1)
    participant K as OS Kernel (Mode Bit = 0)

    Note over U: Executes normal instructions
    U->>K: Invokes System Call (Trap)<br/>Mode Bit flips: 1 → 0
    Note over K: Executes privileged operation<br/>(e.g., Read from Disk)
    K-->>U: Returns result<br/>Mode Bit flips: 0 → 1
    Note over U: Resumes user execution
```

---

## 2. System Calls and Their Types

A **System Call** is the programmatic interface through which a user-space program requests a privileged service from the OS Kernel.

> [!info] APIs vs. System Calls
> Programmers rarely invoke raw system calls directly. Instead, they use high-level **APIs** (like POSIX in Linux/macOS or Win32 in Windows). For example, calling `printf()` in C internally invokes the `write()` system call.

### How Parameters Are Passed to a System Call
When a program makes a system call, it often needs to pass extra data (like a filename or buffer). There are three common methods:
1. **Registers:** Passed directly in CPU registers (fastest, but limited by the number of registers).
2. **Block / Table in Memory:** Parameters are stored in a memory block, and the *address* of that block is passed in a register (used by Linux and Solaris).
3. **Stack:** Pushed onto the program stack by the application and popped off by the OS.

### The 6 Major Categories of System Calls

| Category | Purpose | Linux / UNIX Examples | Windows Examples |
| :--- | :--- | :--- | :--- |
| **1. Process Control** | Create, terminate, load, execute, or wait for processes | `fork()`, `exec()`, `exit()`, `wait()` | `CreateProcess()`, `ExitProcess()` |
| **2. File Management** | Create, delete, open, close, read, and write files | `open()`, `read()`, `write()`, `close()` | `CreateFile()`, `ReadFile()`, `WriteFile()` |
| **3. Device Management** | Request, release, read, or configure I/O devices | `ioctl()`, `read()`, `write()` | `SetConsoleMode()`, `ReadConsole()` |
| **4. Information Maintenance** | Get/set system time, date, process IDs, or system data | `getpid()`, `alarm()`, `sleep()` | `GetCurrentProcessID()`, `Sleep()` |
| **5. Communications (IPC)** | Create/delete connections, send/receive messages, shared memory | `pipe()`, `shmget()`, `mmap()` | `CreatePipe()`, `MapViewOfFile()` |
| **6. Protection** | Control access permissions for files and resources | `chmod()`, `umask()`, `chown()` | `SetFileSecurity()` |

---

## 3. Interrupts and Traps

Modern operating systems are **interrupt-driven**. If there are no processes to execute and no I/O devices to service, the OS sits quietly waiting for an event. Events are signaled by **Interrupts** or **Traps**.

### Interrupt vs. Trap (Exception)

| Feature | Hardware Interrupt | Trap (Software Interrupt / Exception) |
| :--- | :--- | :--- |
| **Trigger Source** | External hardware devices (keyboard, mouse, disk, timer). | Internal software events inside the running process. |
| **Timing** | **Asynchronous** (can happen at any unpredictable moment). | **Synchronous** (occurs at a specific instruction during execution). |
| **Common Examples** | Key press, disk I/O completion, network packet arrival, timer tick. | **System calls**, divide-by-zero, invalid memory access (segmentation fault), page fault. |

### How Interrupt Handling Works
1. A device (or software instruction) sends an interrupt signal to the CPU.
2. The CPU pauses the current process and saves its current state (Program Counter & registers) onto the stack.
3. The CPU switches to **Kernel Mode (`Mode Bit = 0`)**.
4. The CPU looks up the interrupt number in the **Interrupt Vector Table (IVT)**—an array of memory pointers to handler routines.
5. The corresponding **Interrupt Service Routine (ISR)** executes to handle the event.
6. Once finished, the CPU restores the saved state, flips back to **User Mode (`Mode Bit = 1`)**, and resumes the interrupted process.

---

## 4. The Booting Process

**Booting** is the step-by-step process of starting a computer and loading the Operating System into main memory (RAM) when power is turned on.

```mermaid
flowchart TB
    S1[1. Power On<br/>CPU jumps to ROM/Flash] --> S2[2. BIOS / UEFI & POST<br/>Hardware check & init]
    S2 --> S3[3. Bootloader<br/>GRUB / Windows Boot Manager]
    S3 --> S4[4. Kernel Loading<br/>OS Kernel loaded into RAM]
    S4 --> S5[5. Init / Systemd<br/>Starts background services & daemons]
    S5 --> S6[6. User Space<br/>Login Screen / Shell / GUI]
```

### Step-by-Step Breakdown
1. **Power On:** Electricity flows to the motherboard; the CPU initializes its registers and jumps to a fixed memory address in non-volatile firmware (ROM/Flash).
2. **BIOS / UEFI & POST:**
   * **BIOS** (Basic Input/Output System) or modern **UEFI** (Unified Extensible Firmware Interface) runs **POST (Power-On Self-Test)** to verify that essential hardware (RAM, CPU, keyboard, storage) is functioning properly.
3. **Locate & Run Bootloader:**
   * Firmware checks the boot order (SSD, USB, Network) and reads the **MBR** (Master Boot Record) or **GPT/EFI System Partition** to load the **Bootloader** (e.g., **GRUB** on Linux, **Windows Boot Manager** on Windows).
4. **Kernel Initialization:**
   * The Bootloader locates the OS Kernel image on disk, loads it into RAM, and hands control over to the Kernel.
   * The Kernel initializes memory management, CPU scheduling, device drivers, and mounts the root file system.
5. **Init Process (PID 1):**
   * The Kernel launches the very first user-space process (e.g., `systemd` or `init` on Linux, `smss.exe` on Windows), which starts all background system services (networking, audio, display manager).
6. **Login / User Interface:**
   * The system presents the login prompt or desktop environment, ready for user interaction.

> [!tip] Cold Boot vs. Warm Boot
> * **Cold Boot (Hard Boot):** Starting the computer from a completely powered-off state. Runs the full POST hardware check.
> * **Warm Boot (Soft Boot):** Restarting the computer via the OS (e.g., "Restart" button) without cutting power. Often skips parts of the hardware POST.

---

## 5. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **What happens if a user program tries to execute a privileged instruction in User Mode?**
>    * *Answer:* The CPU hardware detects the violation (since `Mode Bit = 1`), refuses to execute the instruction, and generates a **trap** to the OS Kernel, which typically terminates the offending process.
> 2. **What is the difference between a Hardware Interrupt and a Trap?**
>    * *Answer:* A **Hardware Interrupt** is *asynchronous* and generated by external hardware (like a keyboard or disk). A **Trap** is *synchronous* and generated by the currently executing program (either intentionally via a system call, or unintentionally via an error like divide-by-zero).
> 3. **What is the role of the Interrupt Vector Table (IVT)?**
>    * *Answer:* It is a lookup table in memory that maps each interrupt number to the starting memory address of its corresponding **Interrupt Service Routine (ISR)**.
> 4. **What is the difference between BIOS/UEFI and a Bootloader?**
>    * *Answer:* **BIOS/UEFI** is motherboard firmware that tests hardware (POST) and locates the bootable drive. The **Bootloader** (like GRUB) is software stored on the drive that actually loads the OS Kernel into RAM.

---
