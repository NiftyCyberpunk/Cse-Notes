# Protection Models, Domains & Access Control

> [!abstract] Chapter Overview
> A modern multi-user Operating System must prevent processes from interfering with each other—whether accidentally (due to bugs) or maliciously (due to attacks). This chapter distinguishes **Protection** from **Security**, introduces **Protection Domains** and the **Access Matrix**, and compares the two foundational ways to implement access control: **Access Control Lists (ACLs)** and **Capability-Based Security**.

---

## 1. Protection vs. Security

Although often used together, **Protection** and **Security** address two different layers of defense:

| Feature | Protection | Security |
| :--- | :--- | :--- |
| **Scope** | **Internal** to the computer system | **External** environment & whole-system defense |
| **Primary Goal** | Controls **which processes/users** can access **which OS resources** (files, memory, CPU, devices) | Defends the system against **external attackers, malware, unauthorized access, and data theft** |
| **Mechanism** | OS kernel enforcement (CPU rings, page tables, ACLs, capabilities) | Authentication, encryption, firewalls, auditing, IDS/IPS |
| **Threat Type** | Both **accidental** bugs (e.g., segfault) and **intentional** misuse | Primarily **malicious** intent |

### Core Guiding Principles
1. **The CIA Triad (Security Goals):**
   * **Confidentiality:** Keeping secret data hidden from unauthorized users.
   * **Integrity:** Ensuring data is not altered or corrupted without authorization.
   * **Availability:** Ensuring authorized users can reliably access the system when needed.
2. **Principle of Least Privilege:** Every program and user should operate with the **minimum set of privileges** necessary to complete their job—limiting the "blast radius" if a process is compromised.
3. **Separation of Policy and Mechanism:**
   * **Mechanism** determines *how* to enforce protection (e.g., hardware permission bits).
   * **Policy** determines *what* will be allowed (e.g., "Alice can read `grades.txt`").

---

## 2. Protection Domains

A computer system is a collection of **Processes** and **Objects** (hardware objects like CPU, memory, printers; software objects like files, semaphores, sockets).

* An **Access Right** is the ability to execute an operation on an object, represented as an ordered pair:
  $$\langle \text{object-name}, \text{rights-set} \rangle$$
  *Example:* $\langle \text{File}_1, \{\text{read}, \text{write}\} \rangle$
* A **Protection Domain** is a **collection of access rights**. Every process executes within a specific protection domain at any given moment.

```mermaid
flowchart LR
    subgraph D1 [Domain D1]
        R1["<File1, {read}>"]
        R2["<Printer, {print}>"]
    end

    subgraph D2 [Domain D2]
        R3["<File1, {read, write}>"]
        R4["<File2, {execute}>"]
    end

    P1((Process P1)) --> D1
    P2((Process P2)) --> D2
    D1 -.->|Domain Switch| D2
```

### Static vs. Dynamic Domain Association
* **Static Association:** A process stays in the same domain for its entire lifetime (violates Least Privilege if it only needs elevated rights briefly).
* **Dynamic Association (Domain Switching):** A process can temporarily switch to a higher-privilege domain when needed, then drop back down.
  * **Hardware Example:** Switching from **User Mode (Ring 3)** to **Kernel Mode (Ring 0)** via a System Call.
  * **UNIX Example (`setuid` bit):** When a normal user runs `/usr/bin/passwd` to change their password, the `setuid` bit temporarily elevates the process's effective domain to **`root`** so it can update `/etc/shadow`, then immediately exits.

---

## 3. The Access Matrix

The **Access Matrix** is a general, abstract model of protection where:
* **Rows** represent **Protection Domains** ($D_1, D_2, \dots, D_n$).
* **Columns** represent **Objects** ($F_1, F_2, \dots, \text{Printer}, \dots$).
* Each cell **`Access[i, j]`** defines the exact set of operations that a process executing in **Domain $D_i$** can perform on **Object $O_j$**.

| Domain \ Object | `File 1` | `File 2` | `File 3` | `Printer` | `D1` | `D2` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **$D_1$** | `read` | | `read` | | | `switch` |
| **$D_2$** | | | | `print` | | |
| **$D_3$** | `read*` | `execute` | | | | |
| **$D_4$** | `owner`, `read`, `write` | | `read` | | `control` | |

### Special Rights for Dynamic Protection
To allow the Access Matrix itself to be modified safely at runtime, **four special rights** are added:
1. **`switch`:** Allows a process in $D_i$ to switch into domain $D_j$ (if `switch` $\in \text{Access}[i, j]$).
2. **`copy` (denoted by `*`):** Allows a domain to copy a specific access right (e.g., `read*`) from its own cell to another domain in the **same column**.
3. **`owner`:** Allows a domain to **add or remove any right** for any domain in that **same column** (the object it owns).
4. **`control`:** Applies only to domain objects; allows $D_i$ to remove any access right from **row $D_j$**.

---

## 4. Implementing the Access Matrix

Storing the full Access Matrix as a 2D array in RAM is completely impractical because it is **enormous and mostly empty (sparse)**. Real operating systems store only the non-empty entries using one of two classic approaches:

### 4.1 Access Control Lists (ACLs) — *Column-Wise Storage*
* Each **Object** (column) stores a list of **`<Domain, Rights>`** pairs specifying who can access it.
* *Example for `File 1`:* $\langle D_1, \{\text{read}\} \rangle \to \langle D_3, \{\text{read*}\} \rangle \to \langle D_4, \{\text{owner, read, write}\} \rangle$.
* **Used By:** **Windows (NTFS ACLs)**, **Linux/UNIX** (condensed into `rwx` User/Group/Other bits + POSIX ACLs).
* **Pros:**
  * **Easy Revocation:** To revoke a user's access to a file, simply delete their entry from that file's ACL—takes effect immediately.
  * Easy to answer: *"Who has access to this file?"*
* **Cons:**
  * Checking permissions on every access can be slower if the ACL is long (mitigated by checking only at `open()` time).
  * Hard to answer: *"What are all the files User X can access?"*

### 4.2 Capability-Based Security (Capability Lists) — *Row-Wise Storage*
* Each **Domain / Process** (row) holds a **Capability List (C-List)** of unforgeable tokens called **Capabilities**—each containing **`<Object Pointer, Rights>`**.
* *Analogy:* A capability is like a **movie ticket or hotel keycard**. Simply **possessing** the valid token grants you access to the object—the OS does not even need to check who you are!
* **Security Requirement:** Capabilities must be **unforgeable** (protected by the OS kernel in kernel memory, tagged hardware memory, or cryptographic signatures).
* **Pros:**
  * **Fast Access Check:** No need to search an ACL; presenting the capability immediately proves authorization.
  * **Easy Delegation:** A process can cleanly pass a specific capability to a helper process (great for enforcing Least Privilege).
* **Cons:**
  * **Revocation Is Very Hard!** Because capabilities can be copied and passed around to other processes, revoking access to a file requires hunting down every process's C-List (or using indirection tables / epoch keys).

---

## 5. Comparison: ACLs vs. Capability-Based Security

| Feature | Access Control Lists (ACLs) | Capability-Based Security |
| :--- | :--- | :--- |
| **Access Matrix Slice** | **Column-wise** (attached to each **Object**) | **Row-wise** (attached to each **Domain / Process**) |
| **Core Mechanism** | Checks *identity* of caller against object's list | Checks *possession* of an unforgeable token |
| **Revoking Access** | **Easy** (edit 1 object's list) | **Difficult** (must track/invalidate distributed tokens) |
| **Delegating Rights** | Harder (requires modifying object ACLs) | **Very Easy** (pass capability to another process) |
| **Least Privilege Fit** | Moderate (often ambient authority per user) | **Excellent** (fine-grained per-process tokens) |
| **Real-World Examples** | NTFS ACLs, UNIX `rwx` / POSIX ACLs | UNIX File Descriptors (once opened), seL4, Fuchsia |

---

## 6. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **What is the difference between Protection and Security in an Operating System?**
>    * *Answer:* **Protection** is an *internal* mechanism that controls how processes and users access OS resources (preventing both accidental bugs and misuse). **Security** is broader, defending the entire system against *external* threats, attackers, and malware using authentication, encryption, and firewalls.
> 2. **Why is the Access Matrix never stored directly as a 2D array in real OSes?**
>    * *Answer:* Because there are thousands of users/domains and millions of files/objects—the 2D matrix would be gigantic and **mostly empty (sparse)**, wasting massive amounts of memory.
> 3. **Why is revoking a user's access to a file much harder in a Capability-Based system than in an ACL-based system?**
>    * *Answer:* In an **ACL** system, all permissions for a file live in one place (on the file itself), so removing a user takes one edit. In a **Capability** system, copies of the capability token may be scattered across many different processes' C-Lists, making it difficult to locate and invalidate all of them.

---

**Next Chapter:** [[02 - Authentication, Authorization & Encryption Basics]]