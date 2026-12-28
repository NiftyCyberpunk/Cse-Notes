# Anomalies & Core Normalization

> [!abstract] Chapter Goal
> Understand why poorly designed tables suffer from data redundancy and anomalies, and learn how to systematically refine a relational schema through **1NF, 2NF, 3NF, and BCNF** using the functional dependencies and prime/non-prime attributes from [[01 - Functional Dependencies & Keys]].

---

## 1. Database Anomalies

When too many unrelated facts are crammed into a single table, **data redundancy** (storing the same information repeatedly) occurs. Redundancy causes three classic **modification anomalies**.

Consider a single, poorly designed table `Student_Course`:

| Roll_No | Student_Name | Dept | Dept_Head | Course_ID | Course_Name |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 101 | Aarav | CS | Dr. Rao | CS101 | DBMS |
| 101 | Aarav | CS | Dr. Rao | CS102 | OS |
| 102 | Meera | CS | Dr. Rao | CS101 | DBMS |
| 103 | Kabir | EE | Dr. Sen | EE201 | Circuits |

### The Three Anomalies

1. **Insertion Anomaly**
   * **Problem:** You cannot insert a new fact because another unrelated fact is missing.
   * **Example:** You cannot add a new department (e.g., `ME`, `Dr. Verma`) or a new course (`CS105`, `AI`) until at least one student enrolls in it—otherwise `Roll_No` (part of the primary key) would be `NULL`.

2. **Update Anomaly**
   * **Problem:** Changing a single piece of data requires updating multiple rows; missing even one row leaves the database in an **inconsistent state**.
   * **Example:** If `Dr. Rao` is replaced as CS `Dept_Head`, you must update every single CS row. If you update row 1 and forget row 2, the table contradicts itself.

3. **Deletion Anomaly**
   * **Problem:** Deleting one fact unintentionally destroys another unrelated, valuable fact.
   * **Example:** If `Kabir` (`103`) drops `EE201` and his row is deleted, we permanently lose the record that the `EE` department exists, that `Dr. Sen` is its head, and that `EE201` is `Circuits`.

---

## 2. Normalization: Concept & Goals

**Normalization** is the systematic process of organizing attributes and tables in a relational database to **minimize redundancy** and **eliminate anomalies**.

* **How it works:** It decomposes (splits) a large, flawed relation into smaller, well-structured relations based on **Functional Dependencies (FDs)** and **Candidate Keys**.
* **Progressive Ladder:** Each normal form is stricter than the one before it:
  $$\text{1NF} \supset \text{2NF} \supset \text{3NF} \supset \text{BCNF}$$
  *(Every relation in BCNF is automatically in 3NF, 2NF, and 1NF.)*

> [!note] Prerequisite Recall from [[01 - Functional Dependencies & Keys|Chapter 1]]
> * **Prime Attribute:** Appears in *at least one* Candidate Key.
> * **Non-Prime Attribute:** Does *not* appear in any Candidate Key.

---

## 3. First Normal Form (1NF)

A relation is in **1NF** if and only if every attribute domain contains only **atomic (indivisible) values**—no multivalued attributes, no composite attributes, and no nested tables.

### Rules for 1NF
* Every cell holds a **single value** (no comma-separated lists or arrays).
* Each column has a unique name and a consistent data type.
* There are no repeating groups of columns (e.g., `Course1`, `Course2`, `Course3`).

> [!example] Converting to 1NF
> **Unnormalized Table (Violates 1NF):**
>
> | Roll_No | Student_Name | Courses |
> | :--- | :--- | :--- |
> | 101 | Aarav | CS101, CS102 |
> | 102 | Meera | CS101 |
>
> **1NF Table (Atomic Values):**
>
> | Roll_No | Student_Name | Course_ID |
> | :--- | :--- | :--- |
> | 101 | Aarav | CS101 |
> | 101 | Aarav | CS102 |
> | 102 | Meera | CS101 |

---

## 4. Second Normal Form (2NF)

A relation is in **2NF** if and only if:
1. It is in **1NF**, AND
2. It has **no Partial Dependencies**.

### What is a Partial Dependency?
A functional dependency $X \rightarrow Y$ is a **partial dependency** if:
* $X$ is a **proper subset** of some Candidate Key ($X \subset \text{CK}$), AND
* $Y$ is a **Non-Prime Attribute**.

> [!tip] Instant 2NF Shortcut
> * If every Candidate Key has only **one attribute** (no composite keys), the relation is **automatically in 2NF**.
> * If every attribute in the relation is a **Prime Attribute** (no non-prime attributes), the relation is **automatically in 2NF**.

> [!example] Converting to 2NF
> Take our 1NF relation: `Enrollment(Roll_No, Course_ID, Student_Name, Dept, Dept_Head, Grade)`
>
> * **Candidate Key:** $\{\text{Roll\_No}, \text{Course\_ID}\}$
> * **Prime Attributes:** $\{\text{Roll\_No}, \text{Course\_ID}\}$
> * **Non-Prime Attributes:** $\{\text{Student\_Name}, \text{Dept}, \text{Dept\_Head}, \text{Grade}\}$
> * **FDs:**
>   1. $\{\text{Roll\_No}, \text{Course\_ID}\} \rightarrow \text{Grade}$ *(Full dependency — OK)*
>   2. $\text{Roll\_No} \rightarrow \text{Student\_Name}, \text{Dept}, \text{Dept\_Head}$ *(Partial dependency! $\text{Roll\_No} \subset \text{CK}$ — **Violates 2NF**)*
>
> **Decomposition into 2NF:**
> * `Student(Roll_No, Student_Name, Dept, Dept_Head)` — PK: `Roll_No`
> * `Takes(Roll_No, Course_ID, Grade)` — PK: `(Roll_No, Course_ID)`

---

## 5. Third Normal Form (3NF)

A relation is in **3NF** if and only if:
1. It is in **2NF**, AND
2. It has **no Transitive Dependencies** of non-prime attributes on a candidate key.

### Formal Exam Definition of 3NF
A relation $R$ is in **3NF** if, for every **non-trivial** functional dependency $X \rightarrow Y$ in $F^+$:
* **Condition A:** $X$ is a **Superkey** of $R$, **OR**
* **Condition B:** $Y$ is a **Prime Attribute** (every attribute in $Y$ belongs to some candidate key).

> [!important] Why the Formal Definition Matters
> The textbook phrase "no transitive dependencies" is a good intuition ($\text{CK} \rightarrow A \rightarrow B$ where $A$ and $B$ are non-prime), but on exams, **always test using Conditions A and B**. If either A or B holds for every non-trivial FD, the table is in 3NF.

> [!example] Converting to 3NF
> Look at the `Student` table we created in 2NF:
> `Student(Roll_No, Student_Name, Dept, Dept_Head)`
>
> * **Candidate Key:** `Roll_No`
> * **FDs:**
>   1. $\text{Roll\_No} \rightarrow \text{Student\_Name}, \text{Dept}$ (`Roll_No` is a superkey — OK)
>   2. $\text{Dept} \rightarrow \text{Dept\_Head}$ (`Dept` is **not** a superkey, and `Dept_Head` is **not** a prime attribute — **Violates 3NF!**)
>
> **Decomposition into 3NF:**
> * `Student(Roll_No, Student_Name, Dept)` — PK: `Roll_No`, FK: `Dept`
> * `Department(Dept, Dept_Head)` — PK: `Dept`
> * `Takes(Roll_No, Course_ID, Grade)` — PK: `(Roll_No, Course_ID)` *(already in 3NF)*

---

## 6. Boyce-Codd Normal Form (BCNF)

**BCNF** is a stricter version of 3NF (sometimes called **3.5NF**). It eliminates the rare anomalies that 3NF still allows when a table has **multiple overlapping candidate keys**.

### Formal Definition of BCNF
A relation $R$ is in **BCNF** if and only if, for every **non-trivial** functional dependency $X \rightarrow Y$ in $F^+$:
* $X$ **must be a Superkey** of $R$.

Notice that BCNF simply **drops Condition B** from 3NF—even if $Y$ is a prime attribute, $X$ *still* has to be a superkey.

> [!example] When 3NF Fails BCNF
> Consider `Course_Instructor(Student, Course, Instructor)` with these rules:
> * Each student takes a course from one instructor: $\{\text{Student}, \text{Course}\} \rightarrow \text{Instructor}$
> * Each instructor teaches only **one** course: $\text{Instructor} \rightarrow \text{Course}$
>
> **Analysis:**
> * **Candidate Keys:** $\{\text{Student}, \text{Course}\}$ and $\{\text{Student}, \text{Instructor}\}$
> * **Prime Attributes:** All three (`Student`, `Course`, `Instructor`).
> * **Is it in 3NF?** **Yes!** For $\text{Instructor} \rightarrow \text{Course}$, `Course` is a prime attribute (satisfies Condition B).
> * **Is it in BCNF?** **No!** In $\text{Instructor} \rightarrow \text{Course}$, `Instructor` is **not** a superkey.
>
> **Decomposition into BCNF:**
> Split along the violating FD ($\text{Instructor} \rightarrow \text{Course}$):
> * $R_1(\text{Instructor}, \text{Course})$ — PK: `Instructor`
> * $R_2(\text{Student}, \text{Instructor})$ — PK: `(Student, Instructor)`

> [!warning] The 3NF vs. BCNF Trade-Off (Bridge to Chapter 3)
> Look closely at the BCNF decomposition above:
> * $R_1(\text{Instructor}, \text{Course})$ preserves $\text{Instructor} \rightarrow \text{Course}$.
> * Neither $R_1$ nor $R_2$ can check $\{\text{Student}, \text{Course}\} \rightarrow \text{Instructor}$ without joining the tables back together!
>
> This is the famous trade-off explored in [[03 - Decomposition Properties | Decomposition Properties]]:
> * **3NF** is *always* achievable with **Lossless Join + Dependency Preservation**.
> * **BCNF** is *always* achievable with **Lossless Join**, but **not always Dependency Preservation**.

---

## Quick-Reference Cheat Sheet

| Normal Form | Eliminates | Formal Check (for every non-trivial FD $X \rightarrow Y$) |
| :--- | :--- | :--- |
| **1NF** | Multivalued / composite attributes | All attributes are atomic |
| **2NF** | Partial dependencies | No proper subset of a CK determines a non-prime attribute |
| **3NF** | Transitive dependencies | $X$ is a **Superkey** **OR** $Y$ is a **Prime Attribute** |
| **BCNF** | All FD-based redundancy | $X$ is a **Superkey** (no exceptions) |

### Fast Exam Decision Flow (Finding the Highest Normal Form)
1. **Decompose** every FD to a **single-attribute RHS** ($X \rightarrow A$), drop trivial FDs, and find all **Candidate Keys**, **Prime Attributes**, and **Non-Prime Attributes**.
2. Check **BCNF**: Is the LHS of *every* non-trivial FD a superkey?
   * If **Yes** $\implies$ Highest NF is **BCNF**.
3. Check **3NF**: For every singleton-RHS FD that failed BCNF, is the RHS a prime attribute?
   * If **Yes** $\implies$ Highest NF is **3NF**.
4. Check **2NF**: Does **any proper subset** $X \subset \text{CK}$ of any Candidate Key contain a **non-prime attribute in its closure $X^+$**? *(Checking closure $X^+$ catches hidden transitive partial dependencies in $F^+$, not just directly listed FDs!)*
   * If **No** $\implies$ Highest NF is **2NF**.
   * If **Yes** $\implies$ Highest NF is **1NF**.

---

**Previous Chapter:** [[01 - Functional Dependencies & Keys]]
**Next Chapter:** [[03 - Decomposition Properties]] *(how to mathematically test whether your 2NF/3NF/BCNF splits are lossless and dependency-preserving).*

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[01 - Introduction to DBMS]] — Redundancy and inconsistency in traditional file systems
- [[08 - Mapping ER Diagrams to Relational Tables]] — First Normal Form (1NF) & multi-valued attributes
- [[01 - Relational Model Fundamentals]] — Atomic domain requirement
<!-- DBMS-LINKS-END -->
