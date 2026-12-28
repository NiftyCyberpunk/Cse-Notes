# 05 - IPC Mechanisms: Pipes, Signals & Sockets

> [!abstract] Chapter Overview
> While **Shared Memory** and **Message Passing** are the theoretical models of IPC (see [[04 - IPC Fundamentals-Shared Memory & Message Passing]]), operating systems expose concrete, practical tools for developers to use. This chapter covers the four most widely used IPC mechanisms: **Ordinary Pipes**, **Named Pipes (FIFOs)**, **Signals**, and **Sockets**.

**Previous Chapter:** [[04 - IPC Fundamentals-Shared Memory & Message Passing]]

---

## 1. Pipes (Ordinary / Anonymous Pipes)

A **Pipe** acts as a conduit allowing two processes to communicate in a classic **Producer–Consumer** fashion: the producer writes to one end (**write-end**), and the consumer reads from the other end (**read-end**).

```mermaid
flowchart LR
    P[Parent Process] -->|Writes to fd[1]| PIPE[(Kernel Pipe Buffer<br/>FIFO Stream)]
    PIPE -->|Reads from fd[0]| C[Child Process]
```

### Key Characteristics of Ordinary Pipes
* **Unidirectional (Half-Duplex):** Data flows in only **one direction**. For two-way communication, you must create **two pipes**.
* **Parent–Child Relationship Required:** Ordinary pipes exist only in kernel memory while the processes are running and cannot be accessed by unrelated processes. A parent creates a pipe (using `pipe(fd)`) and then calls `fork()` so the child inherits the file descriptors (`fd[0]` for reading, `fd[1]` for writing).
* **Temporary:** Automatically destroyed once both processes finish and close their file descriptors.
* **Shell Example:** `ls -l | grep ".md"` — The `|` operator creates an anonymous pipe connecting the output of `ls` to the input of `grep`.

---

## 2. Named Pipes (FIFOs)

**Named Pipes** (called **FIFOs** in UNIX/Linux) overcome the limitations of ordinary pipes by giving the pipe a **name in the file system** (e.g., `/tmp/my_pipe`, created via `mkfifo()`).

### Ordinary Pipes vs. Named Pipes

| Feature | Ordinary (Anonymous) Pipe | Named Pipe (FIFO) |
| :--- | :--- | :--- |
| **Relationship** | Requires **Parent–Child** relationship | Works between **any unrelated processes** |
| **Direction** | Unidirectional (one-way) | Bidirectional (half-duplex in UNIX; full-duplex in Windows) |
| **Persistence** | Exists only while processes are alive | Persists in the **file system** until explicitly deleted |
| **Multiple Processes** | Strictly 2 processes (1 writer, 1 reader) | Multiple processes can open and use it |

> [!info] Note on Disk Storage
> Even though a Named Pipe has a filename in the directory tree, **data is never actually written to the disk**. The filename is just a rendezvous point; the data still flows entirely through a fast **kernel memory buffer**.

---

## 3. Signals

A **Signal** is a lightweight, **asynchronous software notification** sent to a process (by the OS kernel or another process) to inform it that a specific event has occurred. Unlike pipes or sockets, signals **do not carry a data payload**—they only deliver an event number.

### How a Signal Is Handled
1. **Generation:** An event triggers a signal (e.g., user presses `Ctrl + C`, a process divides by zero, or another process calls `kill()`).
2. **Delivery:** The OS kernel delivers the signal to the target process.
3. **Handling:** Every signal is processed by one of two handlers:
   * **Default Signal Handler:** Built into the kernel (usually terminates the process, ignores the signal, or pauses it).
   * **User-Defined Signal Handler:** A custom function registered by the programmer to override the default behavior (e.g., saving work cleanly before exiting).

### Common POSIX Signals

| Signal | Number | Trigger / Meaning | Can Be Caught / Ignored? |
| :--- | :--- | :--- | :--- |
| `SIGINT` | 2 | Interrupt from keyboard (`Ctrl + C`) | Yes |
| `SIGKILL` | 9 | **Force-kill** process immediately | **No** (Cannot be caught or ignored) |
| `SIGSEGV` | 11 | Segmentation Fault (invalid memory access) | Yes |
| `SIGTERM` | 15 | Graceful termination request (default for `kill`) | Yes |
| `SIGSTOP` | 19 | Pause / suspend process execution | **No** (Cannot be caught or ignored) |

---

## 4. Sockets

A **Socket** is an endpoint for communication across a **network** (or between processes on the same machine via `localhost`). Sockets are the foundation of the Internet and **Client–Server** architectures.

### Socket Address Structure
A socket is uniquely identified by an **IP Address** concatenated with a **Port Number**:
$$\text{Socket} = \text{IP Address} + \text{Port Number}$$
*Example:* `192.168.1.10:8080` (IP identifies the machine; Port identifies the specific process/service on that machine).

```mermaid
sequenceDiagram
    participant C as Client Process<br/>(192.168.1.5:51234)
    participant S as Server Process<br/>(93.184.216.34:80)

    Note over S: socket() → bind() → listen()
    C->>S: connect() (Request Connection)
    Note over S: accept() (Establishes Connection)
    C<-->S: send() / recv() (Full-Duplex Data Exchange)
    C->>S: close()
```

### Two Main Types of Sockets
1. **Connection-Oriented (TCP / Stream Sockets):**
   * Reliable, ordered, error-checked byte stream (e.g., Web browsing `HTTP`, `SSH`, Email).
   * Slightly slower due to handshake and acknowledgment overhead.
2. **Connectionless (UDP / Datagram Sockets):**
   * Fast, lightweight packets with no guarantee of delivery or order (e.g., Video streaming, Online gaming, DNS).

---

## 5. Master Comparison: All IPC Mechanisms

| Mechanism | Scope | Direction | Data Volume | Speed | Best Use Case |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Shared Memory** | Same machine | Bidirectional | **Very Large** | **Fastest** | High-speed data sharing (databases, video frames) |
| **Ordinary Pipe** | Same machine (Parent–Child) | Unidirectional | Medium (stream) | Fast | Shell command chaining (`cmd1 \| cmd2`) |
| **Named Pipe (FIFO)** | Same machine (Any process) | Bidirectional | Medium (stream) | Fast | Local client–server communication |
| **Signals** | Same machine | Unidirectional | **None** (event ID only) | Instant | Process control, interrupts, error notifications |
| **Sockets** | **Local or Network** | **Full-Duplex** | Large (stream/packets) | Moderate (network) | Web servers, chat apps, distributed systems |

---

## 6. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **Why can't an ordinary pipe be used between two completely unrelated processes?**
>    * *Answer:* Because an ordinary pipe has no name in the file system. The only way two processes can access the same ordinary pipe is by inheriting its file descriptors through `fork()` (a parent–child relationship).
> 2. **What is the difference between `SIGTERM` (15) and `SIGKILL` (9)?**
>    * *Answer:* `SIGTERM` politely asks a process to terminate, allowing it to catch the signal, save data, and clean up. `SIGKILL` is handled strictly by the OS kernel—it cannot be caught or ignored and immediately destroys the process.
> 3. **What two pieces of information uniquely define a network Socket?**
>    * *Answer:* An **IP Address** (identifying the host machine) and a **Port Number** (identifying the specific process/service on that machine).

---