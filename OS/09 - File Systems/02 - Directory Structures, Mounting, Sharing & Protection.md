# Directory Structures, Mounting, Sharing & Protection

> [!abstract] Chapter Overview
> A disk can hold millions of files. To keep them organized, accessible, and secure, operating systems use **Directory Structures** to map human-readable file names to their underlying disk locations. This chapter covers the **5 Directory Structures**, **Hard vs. Symbolic Links**, **File System Mounting**, **File Sharing & Consistency Semantics**, and **File Protection & Permissions**.

**Previous Chapter:** [[01 - File Concepts, Operations & Access Methods]]

---

## 1. Directory Structures

A **Directory** is essentially a **symbol table** that translates human-readable file names into their directory entries (or Inode numbers). Over time, OSes have evolved through **five directory structures**:

### 1.1 Single-Level Directory
* **Structure:** All files are contained in **one single directory** for all users.
* **Limitations:**
  * **Naming Problem:** Every file must have a **unique name** (two users cannot both have a file named `notes.txt`).
  * **Grouping Problem:** Cannot organize files into folders by project or category.

### 1.2 Two-Level Directory
* **Structure:** Each user gets their own private **User File Directory (UFD)**, all listed under a single **Master File Directory (MFD)**.
* **Pros:** Solves the naming collision problem between different users (`user1/notes.txt` vs. `user2/notes.txt`).
* **Cons:** Users still cannot create subdirectories to group their own files, and sharing files between users is difficult.

### 1.3 Tree-Structured Directory *(Most Common)*
* **Structure:** Generalizes the two-level structure into an arbitrary-height **tree** of directories and subdirectories starting from a single **Root Directory** (`/` in UNIX/Linux, `C:\` in Windows).
* **Path Names:**
  * **Absolute Path:** Starts from the root directory (e.g., `/home/alice/os/notes.md`).
  * **Relative Path:** Starts from the **Current Working Directory** (e.g., `./os/notes.md`).
* **Pros:** Clean grouping, efficient searching, easy path navigation.
* **Cons:** Strictly prohibits sharing a file or directory across two different branches (each file has only one parent).

### 1.4 Acyclic-Graph Directory
* **Structure:** Extends the tree structure by allowing **shared subdirectories and files**—the same file or folder can appear in two different directories simultaneously (forming a **Directed Acyclic Graph (DAG)**, with **no cycles**).
* **Implementation:** Implemented using **Links** (Hard Links or Symbolic Links).
* **Challenge:** **Dangling Pointers** on deletion—if one user deletes a shared file, the other user's link could point to invalid/reused disk blocks.

```mermaid
flowchart TB
    ROOT["/ (Root)"] --> U1["home/alice"]
    ROOT --> U2["home/bob"]
    U1 --> F1["project.c"]
    U2 -.->|Shared Link| F1
    U1 --> D1["shared_docs/"]
    U2 -.->|Shared Link| D1
```

### 1.5 General Graph Directory
* **Structure:** Allows **cycles** (e.g., a subdirectory linking back to its own parent directory).
* **Major Problems:**
  1. **Infinite Loops** during directory traversal or file searches (requires cycle-detection algorithms).
  2. **Garbage Collection:** Simple reference counting fails when a cycle of directories references itself even after being disconnected from the root!

---

## 2. Hard Links vs. Symbolic (Soft) Links

In UNIX/Linux acyclic-graph directories, file sharing is implemented in two ways:

| Feature | Hard Link | Symbolic (Soft) Link |
| :--- | :--- | :--- |
| **How It Works** | Creates another directory entry pointing directly to the **exact same Inode number** | Creates a small special file containing the **path name** of the target file |
| **Inode Number** | **Identical** to the original file | Has its **own unique Inode number** |
| **If Original File Is Deleted** | **Data survives!** File is only deleted when the link count drops to $0$ | **Link breaks** (becomes a *Dangling Pointer*) |
| **Cross File Systems / Partitions?** | **No** (Inodes are unique only within one partition) | **Yes** (stores a path, can point anywhere) |
| **Can Link to Directories?** | **No** (prevented by OS to avoid cycles) | **Yes** |

---

## 3. File System Mounting

Just as a file must be **opened** before it can be used, a **File System** (on a hard drive partition, USB stick, or network drive) must be **Mounted** before it can be accessed by processes.

* **Mount Point:** An existing (usually empty) directory in the current directory tree where the new file system is attached (e.g., `/mnt/usb` or `/home`).
* **Mount Table:** An in-memory OS table tracking all currently mounted file systems and their mount points.
* **Effect:** Once mounted, the OS seamlessly merges the new file system's root into the existing directory tree—users access files on the USB drive using normal paths without worrying about which physical device they live on.

```mermaid
flowchart TB
    subgraph EXISTING [Existing Root File System]
        R["/"] --> BIN["bin/"]
        R --> MNT["mnt/ (Mount Point)"]
    end

    subgraph NEWFS [Unmounted USB File System]
        UR["USB Root"] --> P["photos/"]
        UR --> D["docs/"]
    end

    NEWFS -.->|mount /dev/sdb1 /mnt| MNT
```

---

## 4. File Sharing & Consistency Semantics

On multi-user systems, sharing files requires managing **User IDs (UID)**, **Group IDs (GID)**, and **concurrent access**.

### Remote File Systems
Files can also be shared across a network using a **Client–Server Model**:
* **NFS (Network File System):** Standard UNIX/Linux protocol for mounting remote directories over a network.
* **SMB / CIFS:** Standard Windows file-sharing protocol.

### Consistency Semantics
When **multiple users read and write the same shared file simultaneously**, Consistency Semantics define *when* modifications made by User A become visible to User B:

1. **UNIX Semantics:**
   * Writes to an open file by one user are **visible immediately** to all other users who have the same file open.
   * *(Standard for local file systems, but hard to maintain over slow networks).*
2. **Session Semantics (e.g., AFS — Andrew File System):**
   * Writes to an open file are **not** visible to other users immediately.
   * Once the file is **closed**, all changes become visible to *future* sessions that open the file.
3. **Immutable-Shared-Files Semantics:**
   * Once a file is declared as shared, it **cannot be modified** (read-only). Its name cannot be reused, making caching trivial and eliminating write conflicts.

---

## 5. File Protection and Permissions

**Protection** controls *who* can access a file and *what operations* they are allowed to perform: **Read (`r`)**, **Write (`w`)**, **Execute (`x`)**, Append, Delete, and List.

### 5.1 Access Control Lists (ACLs)
* Every file has an **Access Control List (ACL)** specifying the exact **user names** and the **types of access** allowed for each user.
* *Pros:* Fine-grained, precise control.
* *Cons:* **Variable length**—ACLs can grow very large and consume significant space in directory entries/inodes.

### 5.2 UNIX `rwx` Permission Model (Condensed ACL)
To keep metadata compact, UNIX/Linux condenses all users into **3 fixed classes**, each with **3 permission bits (`r`, `w`, `x`)** — requiring only **$9$ bits** total:

1. **Owner / User (`u`):** The user who created the file.
2. **Group (`g`):** A set of users sharing similar access needs.
3. **Others / World (`o`):** All other users on the system.

#### Octal (`chmod`) Bitmask Encoding
Each permission bit has a binary weight:
* **Read (`r`)** $= 4$ ($100_2$)
* **Write (`w`)** $= 2$ ($010_2$)
* **Execute (`x`)** $= 1$ ($001_2$)

| Octal Digit | Binary | Permissions | Meaning |
| :---: | :---: | :---: | :--- |
| `7` | `111` | `rwx` | Full access (Read + Write + Execute) |
| `6` | `110` | `rw-` | Read + Write |
| `5` | `101` | `r-x` | Read + Execute |
| `4` | `100` | `r--` | Read-only |
| `0` | `000` | `---` | No access |

> [!example] Decoding `chmod 754 script.sh`
> * **User (`7` = `rwx`):** Can read, write, and execute.
> * **Group (`5` = `r-x`):** Can read and execute (cannot modify).
> * **Others (`4` = `r--`):** Can only read.
> * Displayed in `ls -l` as: **`-rwxr-xr--`**

---

## 6. Quick Revision & Exam Check

> [!question] Self-Check Questions
> 1. **What happens to a Hard Link vs. a Symbolic Link if the original file is deleted?**
>    * *Answer:* For a **Hard Link**, the file's data remains completely intact because the link points directly to the same Inode (data is only freed when the link count hits $0$). For a **Symbolic Link**, the link breaks and becomes a **dangling pointer** because it only stored the deleted file's path name.
> 2. **Why do modern OSes restrict Hard Links on directories?**
>    * *Answer:* Allowing hard links to directories could create **cycles** (turning an Acyclic-Graph into a General Graph), which causes infinite loops during directory searches and breaks reference-count garbage collection.
> 3. **What is the difference between UNIX Consistency Semantics and Session Semantics?**
>    * *Answer:* Under **UNIX Semantics**, writes to a shared file are visible to other open readers **immediately**. Under **Session Semantics**, writes are kept local until the writer **closes** the file, after which only *newly opened* sessions see the updated version.

---

**Next Chapter:** [[03 - File Allocation Methods & Free Space Management]]