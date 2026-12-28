# Higher Normal Forms & Denormalization

> [!abstract] Chapter Goal
> Move beyond standard Functional Dependencies to handle rarer structural redundancies (**4NF** and **5NF**), and then flip the perspective to **Denormalization**—understanding when real-world databases intentionally break normalization rules for speed.

---

## 1. Fourth Normal Form (4NF)

Even if a table is in **BCNF** (zero FD-based redundancy), it can still suffer from severe redundancy if it stores **two or more independent multivalued facts** about the same entity in a single table.

### Multivalued Dependency (MVD)
A **Multivalued Dependency** is written as:
$$X \twoheadrightarrow Y$$
Read as: **"$X$ multidetermines $Y$"**.

* **Intuition:** For a single value of $X$, there is a well-defined **set** of values for $Y$, and this set is completely **independent** of the remaining attributes $Z = R - (X \cup Y)$.
* **Symmetry Rule:** Whenever $X \twoheadrightarrow Y$ holds on $R(X, Y, Z)$, then $X \twoheadrightarrow Z$ also holds (often written together as $X \twoheadrightarrow Y \mid Z$).
* **Trivial MVD:** $X \twoheadrightarrow Y$ is **trivial** if $Y \subseteq X$ OR $X \cup Y = R$.

### Formal Definition of 4NF
A relation $R$ is in **4NF** if and only if:
1. It is in **BCNF**, AND
2. For every **non-trivial** multivalued dependency $X \twoheadrightarrow Y$, $X$ is a **Superkey** of $R$.

> [!example] Worked Example: BCNF Table that Violates 4NF
> Consider `Student_Info(Student_ID, Course, Hobby)` where a student can take multiple courses and have multiple hobbies independently.
>
> | Student_ID | Course | Hobby |
> | :--- | :--- | :--- |
> | 101 | DBMS | Chess |
> | 101 | DBMS | Music |
> | 101 | OS | Chess |
> | 101 | OS | Music |
>
> * **Candidate Key:** All three attributes $\{\text{Student\_ID}, \text{Course}, \text{Hobby}\}$ (an all-key relation).
> * **Is it in BCNF?** **Yes!** There are no non-trivial FDs at all.
> * **What's wrong?** To avoid bias, you must store the **Cartesian product** of courses $\times$ hobbies. If student `101` adds 1 new hobby, you must insert a new row for *every* course they take!
> * **MVDs:** $\text{Student\_ID} \twoheadrightarrow \text{Course}$ and $\text{Student\_ID} \twoheadrightarrow \text{Hobby}$. Since `Student_ID` is **not** a superkey, this **violates 4NF**.
>
> **Decomposition into 4NF:**
> * `Student_Course(Student_ID, Course)`
> * `Student_Hobby(Student_ID, Hobby)`

---

## 2. Fifth Normal Form (5NF / PJNF)

**5NF**—also called **Project-Join Normal Form (PJNF)**—deals with **Join Dependencies (JDs)**. It is the final normal form based on projection and natural join.

### Join Dependency (JD)
A relation $R$ has a **Join Dependency** $\bowtie(R_1, R_2, \dots, R_n)$ if $R$ can be **losslessly reconstructed** by joining its projections $R_1, R_2, \dots, R_n$:
$$R = \pi_{R_1}(R) \bowtie \pi_{R_2}(R) \bowtie \dots \bowtie \pi_{R_n}(R)$$

* Unlike 2NF–4NF (which always split a table into **2** tables at a time), a 5NF violation can **only** be fixed by splitting a table into **3 or more** tables simultaneously—any 2-table split is lossy!

### Formal Definition of 5NF
A relation $R$ is in **5NF** if and only if:
1. It is in **4NF**, AND
2. Every **non-trivial Join Dependency** in $R$ is implied by the **Candidate Keys** of $R$ (in plain English: the table cannot be losslessly decomposed into smaller tables without losing information, unless the split is just along candidate keys).

> [!example] Worked Example: Classic 5NF Violation (3-Way Cyclic Constraint)
> Consider `Supply(Agent, Company, Product)` with a special business rule:
> *"If an Agent represents a Company, AND the Company makes a Product, AND the Agent sells that Product, then the Agent MUST sell that Product for that Company."*
>
> | Agent | Company | Product |
> | :--- | :--- | :--- |
> | Smith | Ford | Car |
> | Smith | GM | Truck |
> | Smith | Ford | Truck |
>
> * **Is it in 4NF?** **Yes!** There are no non-trivial FDs or MVDs.
> * **Problem:** If `Ford` starts making `Bus` and `Smith` already sells `Bus`, you are forced to insert `(Smith, Ford, Bus)` even though it's already implied by the three pairwise relationships.
> * **Decomposition into 5NF (3-way split):**
>   * $R_1(\text{Agent}, \text{Company})$
>   * $R_2(\text{Company}, \text{Product})$
>   * $R_3(\text{Agent}, \text{Product})$
>
> Joining all three ($R_1 \bowtie R_2 \bowtie R_3$) losslessly rebuilds the original table, and no further non-trivial lossless decomposition is possible.

> [!note] Practical Reality
> 5NF violations are **extremely rare** in real-world databases because they require a strict symmetric/cyclic business rule across 3+ attributes. Most production schemas stop at **3NF** or **BCNF**.

---

## 3. Denormalization

**Denormalization** is the process of **intentionally introducing controlled redundancy** into a previously normalized database schema to improve **read query performance**.

> [!warning] Crucial Distinction
> **Denormalization $\neq$ Unnormalized!**
> You should always **normalize first** (usually to 3NF/BCNF) so you fully understand the data relationships, and only then *selectively* denormalize specific tables where profiling proves that `JOIN`s are causing a bottleneck.

### Why Denormalize?
Normalization splits data across many tables, which makes writes safe and fast—but complex read queries require expensive **multi-table `JOIN`s**. Denormalization trades extra storage and slower writes for **faster reads**.

### Common Denormalization Techniques
1. **Storing Derived / Pre-Computed Columns:**
   * Example: Storing `Total_Amount` directly in the `Orders` table instead of running `SUM(Price * Qty)` across `Order_Items` on every page load.
2. **Duplicating Frequently Joined Attributes:**
   * Example: Copying `Customer_Name` into the `Orders` table so order history screens don't have to `JOIN Orders` with `Customers`.
3. **Summary / Reporting Tables (Materialized Views):**
   * Example: Maintaining a `Monthly_Sales_Summary` table for executive dashboards instead of aggregating millions of raw transaction rows in real time.

### Normalized vs. Denormalized Trade-Offs

| Factor | Normalized (3NF / BCNF) | Denormalized |
| :--- | :--- | :--- |
| **Best Workload** | **OLTP** (Banking, E-commerce, Write-heavy) | **OLAP** (Analytics, Dashboards, Read-heavy) |
| **Read Speed (`SELECT`)** | Slower (requires multiple `JOIN`s) | **Faster** (fewer or zero `JOIN`s) |
| **Write Speed (`INSERT`/`UPDATE`)** | **Faster** (update 1 row in 1 table) | Slower (must update duplicated copies) |
| **Data Integrity** | **High** (anomalies prevented by schema) | Lower (app code or triggers must keep copies in sync) |
| **Storage Space** | **Minimal** (no redundant data) | Higher (duplicate data stored) |

---

## Master Unit Cheat Sheet (Chapters 1–4)

| Normal Form | Core Dependency Handled | What It Eliminates |
| :--- | :--- | :--- |
| **1NF** | Domain atomicity | Multivalued / composite attributes & repeating groups |
| **2NF** | Functional Dependency (FD) | Partial dependencies (proper subset of CK $\rightarrow$ non-prime) |
| **3NF** | Functional Dependency (FD) | Transitive dependencies (non-superkey $\rightarrow$ non-prime) |
| **BCNF** | Functional Dependency (FD) | All FD-based redundancy (every non-trivial LHS must be a superkey) |
| **4NF** | Multivalued Dependency (MVD) | Independent multivalued facts stored in one table ($X \twoheadrightarrow Y$) |
| **5NF** | Join Dependency (JD) | Cyclic multi-way join redundancies ($\bowtie(R_1, R_2, \dots, R_n)$) |
| **Denormalization** | *(Intentional trade-off)* | Eliminates expensive `JOIN`s at the cost of controlled redundancy |

---

**Previous Chapter:** [[03 - Decomposition Properties]]

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[06 - Views & Procedural SQL Objects]] — Materialized views for pre-aggregated reporting
- [[01 - NoSQL Foundations & Core Data Models]] — Embedding & denormalization in Document and Wide-Column stores
- [[04 - SQL vs. NoSQL & Database Selection]] — OLTP normalization vs. NoSQL/OLAP denormalization
<!-- DBMS-LINKS-END -->
