# Virtualization, Hypervisors & Containers

> [!abstract] Chapter Overview
> Cloud computing relies on packing dozens of isolated workloads onto a single physical server without letting them interfere with each other. This chapter covers **Hardware Virtualization** (how multiple full Operating Systems share one CPU), **Type 1 vs. Type 2 Hypervisors**, and **Containers**—the lightweight, OS-level virtualization powering modern DevOps and cloud-native infrastructure.

**Previous Chapter:** [[01 - Multiprocessor, NUMA & Distributed Systems]]

---

## 1. Virtualization Fundamentals

**Virtualization** is a technology that abstracts physical hardware (CPU, RAM, disk, network) to create multiple isolated **Virtual Machines (VMs)**. Each VM runs its own complete **Guest Operating System** and believes it owns the entire physical machine.

The software layer that creates, manages, and schedules these VMs is called a **Hypervisor** (or **Virtual Machine Monitor — VMM**).

### How CPUs Virtualize Privileged Instructions
Normally, an OS expects to run in **Ring 0 (Kernel Mode)**. However, if a Guest OS runs directly in Ring 0, it could crash the host or spy on other VMs. Therefore, the Hypervisor runs in Ring 0 and pushes the Guest OS to a less-privileged mode—handling privileged instructions using one of **four techniques**:

1. **Trap-and-Emulate (Classic Virtualization):**
   * Normal instructions execute natively on the CPU at full speed.
   * When the Guest OS executes a privileged instruction, it **traps** to the Hypervisor, which safely **emulates** the instruction on behalf of the guest.
   * *Limitation:* Older **x86 CPUs** had several "sensitive" instructions that failed silently instead of trapping, breaking pure Trap-and-Emulate.
2. **Binary Translation (Full Virtualization):**
   * Pioneered by VMware for older x86 CPUs. The Hypervisor scans the Guest OS's binary code on the fly and **dynamically rewrites** non-trapping sensitive instructions into safe hypervisor calls.
3. **Paravirtualization:**
   * Instead of tricking an unmodified OS, the **Guest OS kernel is explicitly modified** to know it is running inside a VM. Instead of executing slow trapping instructions, the guest makes direct, high-speed **Hypercalls** to the Hypervisor *(e.g., Xen)*.
4. **Hardware-Assisted Virtualization *(Modern Standard)*:**
   * Modern CPUs (**Intel VT-x** and **AMD-V**) add hardware support specifically for virtualization—introducing a new privilege level (**VMX Root Mode**, informally called *"Ring -1"*) for the Hypervisor.
   * The Guest OS runs natively in **VMX Non-Root Mode** (its own Ring 0), and hardware automatically traps sensitive operations to the Hypervisor with minimal overhead.
   * **Memory Virtualization:** Hardware **Extended Page Tables (EPT / NPT)** translate Guest Virtual $\to$ Guest Physical $\to$ Host Physical addresses directly in the MMU.

---

## 2. Hypervisors: Type 1 vs. Type 2

Hypervisors are divided into **two architectural categories**:

```mermaid
flowchart TB
    subgraph T1 [Type 1: Bare-Metal Hypervisor]
        direction TB
        T1A["VM 1 (Guest OS + Apps) | VM 2 (Guest OS + Apps)"]
        T1H[Type 1 Hypervisor<br/><i>VMware ESXi, KVM, Hyper-V, Xen</i>]
        T1HW[Physical Hardware]
        T1A --> T1H --> T1HW
    end

    subgraph T2 [Type 2: Hosted Hypervisor]
        direction TB
        T2A["VM 1 (Guest OS + Apps) | VM 2 (Guest OS + Apps)"]
        T2H[Type 2 Hypervisor<br/><i>VirtualBox, VMware Workstation</i>]
        T2OS[Host Operating System<br/><i>Windows / macOS / Linux</i>]
        T2HW[Physical Hardware]
        T2A --> T2H --> T2OS --> T2HW
    end
```

### Type 1 (Bare-Metal / Native) Hypervisor
* **Architecture:** Installs **directly on top of the physical hardware** with no underlying Host OS.
* **Pros:** **Near-native performance**, minimal overhead, highest security and isolation.
* **Examples:** **VMware ESXi**, **Microsoft Hyper-V**, **Xen**, and **Linux KVM** *(Kernel-based Virtual Machine—a Linux kernel module that turns the Linux kernel itself into a bare-metal Type 1 hypervisor)*.
* **Use Case:** Enterprise data centers and public clouds (AWS, GCP, Azure).

### Type 2 (Hosted) Hypervisor
* **Architecture:** Runs as a **normal user-space application** on top of an existing **Host Operating System** (like Windows or macOS).
* **Pros:** Very easy to install and use on a personal laptop.
* **Cons:** **Higher overhead** because every VM hardware request must pass through both the Hypervisor *and* the Host OS.
* **Examples:** **Oracle VirtualBox**, **VMware Workstation / Fusion**, **Parallels Desktop**.
* **Use Case:** Local software development, testing, and learning.

---

## 3. Containers (OS-Level Virtualization)

Virtual Machines are heavy: running 10 VMs means running **10 separate Guest OS kernels**, wasting gigabytes of RAM and taking tens of seconds to boot.

**Containers** (e.g., **Docker**, **containerd**, **Podman**) solve this using **OS-Level Virtualization**:
* There is **NO Hypervisor** and **NO Guest OS**.
* Every container is simply a **regular isolated process** running directly on the **shared Host OS Kernel**.

```mermaid
flowchart TB
    subgraph CONT [Container Architecture]
        direction TB
        C1["Container 1<br/>App A + Bins/Libs"]
        C2["Container 2<br/>App B + Bins/Libs"]
        ENG[Container Runtime<br/><i>Docker / containerd</i>]
        HOS[Shared Host OS Kernel<br/><i>Namespaces + cgroups + OverlayFS</i>]
        HW[Physical Hardware]
        C1 & C2 --> ENG --> HOS --> HW
    end
```

### The Three Linux Kernel Pillars Behind Containers
Containers are not a single Linux feature—they are built by combining **three core kernel primitives**:

1. **Namespaces (What a process can *SEE* — Isolation):**
   * Wraps global system resources so each container gets its own private view:
     * **`pid`:** Container sees its own process tree (its main app is `PID 1`).
     * **`net`:** Private IP address, network interfaces, routing tables, and port space.
     * **`mnt`:** Private root file system mount points (`/`).
     * **`uts`:** Private hostname and domain name.
     * **`ipc`:** Isolated inter-process communication (shared memory, semaphores).
     * **`user`:** Maps `root` inside the container to an unprivileged user on the host.
2. **cgroups / Control Groups (What a process can *USE* — Resource Limits):**
   * Enforces strict quotas on **CPU cores, RAM limits, Disk I/O, and network bandwidth** so one runaway container cannot starve the host or other containers (preventing the *"noisy neighbor"* problem).
3. **Union File Systems (e.g., OverlayFS):**
   * Stacks **read-only image layers** (e.g., Ubuntu base $\to$ Python runtime $\to$ App code) beneath a single thin **read-write container layer** using **Copy-on-Write (CoW)**.
   * *Benefit:* 50 containers using the same Ubuntu base image share **one single copy** of those files on disk and in RAM!

---

## 4. Comparison: Virtual Machines vs. Containers

| Feature | Virtual Machines (VMs) | Containers (Docker / OCI) |
| :--- | :--- | :--- |
| **Virtualization Level** | **Hardware-level** (via Hypervisor) | **OS-level** (via Namespaces & cgroups) |
| **OS Kernel** | Each VM runs its **own full Guest OS kernel** | All containers **share the Host OS kernel** |
| **Startup Time** | **Slow** (tens of seconds to minutes) | **Instant** (milliseconds to $< 1$ second) |
| **Memory / Disk Footprint** | **Heavy** (Gigabytes per VM) | **Lightweight** (Megabytes per container) |
| **Security & Isolation** | **Strongest** (hardware-enforced boundary) | **Weaker** (a kernel exploit compromises the host) |
| **Cross-OS Support** | **Yes** (run Windows VM on a Linux host) | **Limited** (Linux containers require a Linux kernel) |
| **Best Use Case** | Multi-tenant clouds, running different OSes, strong security boundaries | Microservices, CI/CD pipelines, high-density cloud apps |

---

## 5. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **What is the difference between a Type 1 (Bare-Metal) and a Type 2 (Hosted) Hypervisor?**
>    * *Answer:* A **Type 1 Hypervisor** runs directly on physical hardware with no host OS (high performance, used in data centers, e.g., ESXi/KVM). A **Type 2 Hypervisor** runs as an application on top of an existing Host OS (higher overhead, used on desktops, e.g., VirtualBox).
> 2. **What are the distinct roles of Linux `Namespaces` and `cgroups` in running a Container?**
>    * *Answer:* **Namespaces** provide **isolation** (controlling what a container can *see*—its own PIDs, network, and filesystem). **cgroups** provide **resource limiting** (controlling how much CPU, RAM, and I/O a container is allowed to *use*).
> 3. **Why do Containers start in milliseconds while Virtual Machines take tens of seconds?**
>    * *Answer:* A VM must boot an entire **Guest Operating System kernel**, initialize virtual hardware drivers, and start system services. A container simply launches an isolated **user-space process** directly on the already-running Host OS kernel.

---

**Next Chapter:** [[03 - Linux Kernel Internals (Architecture, Processes, Memory & Scheduling)]]