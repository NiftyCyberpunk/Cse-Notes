# File Concepts, Operations & Access Methods

> [!abstract] Chapter Overview
> Secondary storage devices (HDDs, SSDs, NVMe drives) are physically just massive arrays of raw blocks or sectors. A **File System** abstracts away this low-level hardware complexity, presenting users and applications with a clean, logical view of named **files** and **directories**. This chapter covers **File Concepts & Attributes**, **File Operations**, **File Types**, and **File Access Methods**.

---

## 1. Introduction to File Systems

A **File System** is the OS subsystem responsible for **long-term, persistent storage** of information. It consists of two distinct parts:
1. **A collection of Files:** Each storing related data or programs.
2. **A Directory Structure:** Organizing and providing metadata about all the files in the system.

### What Is a File?
A **File** is a **named collection of related information** recorded on secondary storage. From the user's perspective, a file is the **smallest allotment of logical secondary storage**—data cannot be written to secondary storage unless it is inside a file.

---

## 2. File Attributes (Metadata)

Every file has a set of **attributes** (metadata) stored in its directory entry or File Control Block (FCB / Inode):

| Attribute | Description |
| :--- | :--- |
| **Name** | The only information kept in **human-readable form** (e.g., `report.pdf`). |
| **Identifier** | A unique tag (usually a number, such as an **Inode number**) that identifies the file within the file system. |
| **Type** | Needed for systems that support different file types (executable, text, binary). |
| **Location** | A pointer to the device and the **starting block/location** of the file on secondary storage. |
| **Size** | Current size of the file (in bytes, words, or blocks) and possibly maximum allowed size. |
| **Protection** | Access-control information determining who can **read, write, or execute** the file. |
| **Time, Date & User ID** | Timestamps for creation, last modification, and last access—useful for protection, security, and usage monitoring. |

---

## 3. File Operations

A file is an **Abstract Data Type (ADT)**. The OS provides system calls to perform **six basic file operations**:

1. **Creating a File (`create`):**
   * Find free space in the file system.
   * Create a new entry for the file in the directory.
2. **Opening a File (`open`):**
   * Searches the directory structure for the file name and loads its metadata into an in-memory **Open-File Table**, returning a **File Descriptor (FD)** / handle so subsequent reads/writes don't have to search the disk repeatedly.
3. **Writing a File (`write`):**
   * Uses the file descriptor and a **write pointer** (tracking the current position) to write data and advance the pointer.
4. **Reading a File (`read`):**
   * Uses the file descriptor and a **read pointer** to read data into a user-space buffer and advance the pointer.
   * *(In practice, most OSes maintain a single **Current File-Position Pointer** per open file for both reading and writing).*
5. **Repositioning Within a File (`seek` / `lseek`):**
   * Moves the current file-position pointer to a specific byte offset. **Does NOT perform any actual disk I/O!**
6. **Deleting (`unlink`/`delete`) & Truncating (`truncate`):**
   * **Delete:** Releases all disk blocks belonging to the file and removes its directory entry.
   * **Truncate:** Erases the **contents** of the file (setting size to $0$ and freeing data blocks) while **keeping its attributes** (name, permissions, ownership) intact.

> [!info] Per-Process vs. System-Wide Open-File Tables
> When a file is open, the OS tracks:
> * **Per-Process Open-File Table:** Current file-position pointer, access rights (read-only vs. read-write).
> * **System-Wide Open-File Table:** File location on disk, file size, and **File-Open Count** (how many processes currently have the file open—so the OS knows when it is safe to remove the entry).

---

## 4. File Types

Operating systems need to recognize certain file types (for example, to prevent a user from accidentally executing a text file or printing a binary executable).

### Common Ways OSes Identify File Types
1. **File Name Extensions (e.g., Windows):**
   * The name is split into `name.extension` (e.g., `.exe`, `.bat`, `.c`, `.pdf`, `.jpg`).
   * In Windows, the OS strictly relies on extensions to associate files with applications.
2. **Magic Numbers (e.g., UNIX / Linux):**
   * UNIX does **not** enforce extensions at the kernel level. Instead, the **first few bytes** of a file contain a **Magic Number** identifying its format:
     * `0x7F 'E' 'L' 'F'` $\implies$ Linux ELF Executable
     * `#!/bin/bash` $\implies$ Shell Script
     * `%PDF` $\implies$ PDF Document

---

## 5. File Access Methods

Information stored in a file can be accessed in **three primary ways**:

### 5.1 Sequential Access
* The simplest and most common access method.
* Information in the file is processed **in order, one record/byte after another**.
* Operations: `read_next()`, `write_next()`, `reset()` (rewind to beginning).
* *Examples:* Compilers reading source code, video/audio streaming, reading log files.

```mermaid
flowchart LR
    B[Beginning] --> R1[Record 1] --> R2[Record 2] --> CP[Current Position] --> R4[Record 4] --> E[EOF]
    style CP fill:#2b6cb0,stroke:#1a365d,color:#ffffff
```

### 5.2 Direct Access (Relative Access)
* A file is viewed as a numbered sequence of fixed-length **logical blocks or records**.
* Allows programs to **read or write any block $n$ immediately in any order** without reading the preceding blocks.
* Operations: `read(n)`, `write(n)`, `position_to(n)` (via `lseek()`).
* *Examples:* **Databases** (jumping directly to record #45,000), random-access binary files.

### 5.3 Indexed Access
* Built on top of **Direct Access** for very large files.
* Maintains a separate **Index** containing **keys** and **pointers** to the corresponding blocks in the main file.
* To find a record:
  1. Search the small **Index** (fast, often kept in RAM) to find the block pointer.
  2. Use **Direct Access** to jump straight to that block on disk.
* *Multi-level Index:* For massive databases (millions of records), an index of an index (like a **B+ Tree**) is used.

### Comparison of File Access Methods

| Access Method | How Data Is Reached | Speed for Random Lookup | Best Use Case |
| :--- | :--- | :---: | :--- |
| **Sequential** | One record after another from start | Slow ($O(n)$) | Text files, compilers, media streams |
| **Direct (Relative)** | Jump directly to block number $n$ | **Fast ($O(1)$)** | Databases, fixed-record storage |
| **Indexed** | Lookup key in Index $\to$ Direct jump | **Fast ($O(\log n)$)** | Large searchable databases & key-value stores |

---

## 6. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **What is the difference between Deleting a file and Truncating a file?**
>    * *Answer:* **Deleting** removes the file's directory entry and frees all its disk blocks. **Truncating** frees all its data blocks (resetting file size to $0$) but **preserves the file's directory entry and attributes** (name, permissions, owner).
> 2. **Does the `seek()` / `lseek()` file operation perform any disk I/O?**
>    * *Answer:* **No.** It simply updates the **current file-position pointer** in the OS's in-memory Open-File Table.
> 3. **How does Linux/UNIX know a file is an executable if it has no `.exe` extension?**
>    * *Answer:* It checks the file's **execute permission bit (`x`)** and reads the **Magic Number** in the file's header (e.g., `ELF` for compiled binaries or `#!` for scripts).

---

**Next Chapter:** [[02 - Directory Structures, Mounting, Sharing & Protection]]