# Functional Dependencies & Keys

> [!abstract] Chapter Goal
> Master the dependency rules and mechanical algorithms needed to analyze any relational schema—computing closures, finding all candidate keys, and simplifying rule sets into a minimal cover—before moving on to [[02 - Anomalies & Core Normalization]].

---

## 1. Functional Dependencies (FDs)

A **Functional Dependency (FD)** is a relationship (constraint) between two sets of attributes in a relation $R$. It is written as:

$$X \rightarrow Y$$

Read as: **"$X$ functionally determines $Y$"** or **"$Y$ is functionally dependent on $X$."**

### Formal Definition
Let $R$ be a relation schema and $X, Y \subseteq R$. The functional dependency $X \rightarrow Y$ holds on $R$ if and only if for any two tuples $t_1$ and $t_2$ in any legal instance of $R$:

$$t_1[X] = t_2[X] \implies t_1[Y] = t_2[Y]$$

In plain English: **whenever two rows agree on all attributes in $X$, they must also agree on all attributes in $Y$.**

### Key Terminology
* **Determinant (LHS):** $X$ — the attribute(s) on the left-hand side.
* **Dependent (RHS):** $Y$ — the attribute(s) on the right-hand side.

### Concrete Example
Consider a `Student(Roll_No, Name, Email, Dept)` relation:
* $\text{Roll\_No} \rightarrow \text{Name}$ holds (each roll number belongs to one student).
* $\text{Roll\_No} \rightarrow \text{Email}$ holds.
* $\text{Name} \rightarrow \text{Roll\_No}$ does **not** hold (two different students can share the same name).

> [!warning] Common Exam Trap: Instance vs. Schema
> You **cannot prove** that an FD holds just by looking at a snapshot of sample rows—FDs are defined by real-world business rules (schema level).
> However, you **can disprove** an FD using a single counterexample: two rows with the **same $X$** but **different $Y$**.

---

## 2. Trivial vs. Non-Trivial Dependencies

Functional dependencies are classified based on whether the RHS overlaps with the LHS.

| Category | Formal Condition | Example | Significance |
| :--- | :--- | :--- | :--- |
| **Trivial FD** | $Y \subseteq X$ | $AB \rightarrow A$, $A \rightarrow A$ | Always true in every relation; adds zero new constraint information. |
| **Non-Trivial FD** | $Y \not\subseteq X$ | $AB \rightarrow BC$ | At least one attribute in $Y$ is not in $X$; carries real information. |
| **Completely Non-Trivial FD** | $X \cap Y = \emptyset$ | $A \rightarrow B$, $AB \rightarrow CD$ | No overlap between $X$ and $Y$; the cleanest form used in normalization. |

> [!tip] Quick Check
> If you see $AB \rightarrow BC$, it is **non-trivial** (since $C \notin AB$), but **not completely non-trivial** (since $B$ appears on both sides). Removing $B$ from the RHS gives the completely non-trivial equivalent $AB \rightarrow C$.

---

## 3. Armstrong's Axioms

Given an initial set of FDs $F$, other FDs are logically implied by $F$. The set of **all** FDs logically implied by $F$ is called the **closure of $F$**, denoted $F^+$.

**Armstrong's Axioms** are a set of inference rules used to derive $F^+$ from $F$. They are:
* **Sound:** Every FD derived using these rules is guaranteed to be valid.
* **Complete:** Every valid FD in $F^+$ can be derived using these rules.

### Primary Axioms (Core Rules)

| Axiom | Formal Rule | Intuition |
| :--- | :--- | :--- |
| **Reflexivity** | If $Y \subseteq X$, then $X \rightarrow Y$ | Generates all trivial FDs. |
| **Augmentation** | If $X \rightarrow Y$, then $XZ \rightarrow YZ$ | Adding the same attribute(s) $Z$ to both sides preserves the FD. |
| **Transitivity** | If $X \rightarrow Y$ and $Y \rightarrow Z$, then $X \rightarrow Z$ | Chains dependencies together. |

### Secondary Rules (Derived Shortcuts)
These can be proven from the three primary axioms and save time during derivations:

| Rule | Formal Rule | Practical Use |
| :--- | :--- | :--- |
| **Union** | If $X \rightarrow Y$ and $X \rightarrow Z$, then $X \rightarrow YZ$ | Combines multiple FDs sharing the same LHS. |
| **Decomposition** | If $X \rightarrow YZ$, then $X \rightarrow Y$ and $X \rightarrow Z$ | Splits a multi-attribute RHS into single attributes. |
| **Pseudo-transitivity** | If $X \rightarrow Y$ and $WY \rightarrow Z$, then $WX \rightarrow Z$ | Substitutes $X$ for $Y$ inside another FD's LHS. |

> [!danger] Never Split the LHS!
> Decomposition applies **only to the RHS**.
> * $X \rightarrow YZ \implies X \rightarrow Y \text{ and } X \rightarrow Z$ (**Valid**)
> * $XY \rightarrow Z \implies X \rightarrow Z \text{ and } Y \rightarrow Z$ (**INVALID!**)

---

## 4. Attribute Closure ($X^+$)

Computing the full FD closure $F^+$ is exponential in size. Instead, we compute the **attribute closure** $X^+$: the set of all attributes functionally determined by $X$ under $F$.

### Algorithm to Compute $X^+$
1. Initialize $\text{result} = X$.
2. Loop through every FD $A \rightarrow B$ in $F$:
   * If $A \subseteq \text{result}$, then set $\text{result} = \text{result} \cup B$.
3. Repeat Step 2 until a complete pass over $F$ adds no new attributes.
4. Return $\text{result}$ as $X^+$.

> [!example] Worked Example: Attribute Closure
> Given $R(A, B, C, D, E)$ and $F = \{A \rightarrow B,\; BC \rightarrow D,\; D \rightarrow E\}$, find $(AC)^+$.
>
> 1. Start: $(AC)^+ = \{A, C\}$
> 2. Apply $A \rightarrow B$ (since $A \subseteq \{A, C\}$): $(AC)^+ = \{A, B, C\}$
> 3. Apply $BC \rightarrow D$ (since $BC \subseteq \{A, B, C\}$): $(AC)^+ = \{A, B, C, D\}$
> 4. Apply $D \rightarrow E$ (since $D \subseteq \{A, B, C, D\}$): $(AC)^+ = \{A, B, C, D, E\}$
> 5. All attributes of $R$ are covered $\implies$ Stop.

### Three Core Uses of $X^+$
1. **FD Membership Test:** $X \rightarrow Y \in F^+$ if and only if $Y \subseteq X^+$.
2. **Superkey Test:** $X$ is a **superkey** of $R$ if and only if $X^+ = R$.
3. **Equivalence of Two FD Sets ($F \equiv G$):**
   * $F$ **covers** $G$ if for every $X \rightarrow Y \in G$, $Y \subseteq X^+$ (computed using $F$).
   * $F \equiv G$ if $F$ covers $G$ **and** $G$ covers $F$.

---

## 5. Candidate Key Finding

### Key Hierarchy
* **Superkey:** Any attribute set $K$ such that $K^+ = R$.
* **Candidate Key (CK):** A **minimal superkey**—$K^+ = R$, and no proper subset of $K$ is a superkey.
* **Primary Key (PK):** One candidate key chosen by the database designer.
* **Prime Attribute:** An attribute that belongs to **at least one** candidate key.
* **Non-Prime Attribute:** An attribute that does **not** belong to any candidate key.

### Fast Exam Method: Attribute Classification
Instead of testing all $2^n$ subsets of $R$, classify every attribute of $R$ into three buckets based on $F$:

1. **Essential ($E$) — Appears ONLY on the LHS, or NOWHERE in $F$:**
   * Cannot be derived from any other attribute.
   * **Must** be part of *every* candidate key.
2. **Useless ($U$) — Appears ONLY on the RHS:**
   * Never helps determine anything else.
   * Can **never** be part of any candidate key.
3. **Middle ($M$) — Appears on BOTH LHS and RHS:**
   * May or may not be needed to complete a candidate key.

### Step-by-Step Procedure
1. Compute $E^+$.
   * If $E^+ = R$, then **$E$ is the unique candidate key**. Stop.
2. If $E^+ \neq R$, combine $E$ with attributes from $M$ in increasing size:
   * First test $E \cup \{m\}$ for each $m \in M$.
   * Then test $E \cup \{m_1, m_2\}$ for pairs in $M$, and so on.
3. Whenever a set $K$ satisfies $K^+ = R$:
   * Record $K$ as a **Candidate Key**.
   * **Prune:** Never test any superset of $K$ (it would be a superkey, not minimal).

> [!example] Worked Example 1: Multiple Candidate Keys
> Given $R(A, B, C, D)$ and $F = \{A \rightarrow B,\; B \rightarrow C,\; C \rightarrow A\}$, find all candidate keys.
>
> * **Buckets:**
>   * Essential ($E$): $\{D\}$ (appears nowhere in $F$)
>   * Useless ($U$): $\emptyset$
>   * Middle ($M$): $\{A, B, C\}$
> * **Step 1:** $D^+ = \{D\} \neq R$.
> * **Step 2 (Size 1 from $M$):**
>   * $(AD)^+ = \{A, B, C, D\} = R \implies$ **CK: $AD$**
>   * $(BD)^+ = \{B, C, A, D\} = R \implies$ **CK: $BD$**
>   * $(CD)^+ = \{C, A, B, D\} = R \implies$ **CK: $CD$**
> * **Step 3:** Any size-2 combination from $M$ (e.g., $ABD$) is a superset of an existing CK, so stop.
>
> **Result:** Candidate Keys = $\{AD, BD, CD\}$.
> * Prime Attributes: $\{A, B, C, D\}$
> * Non-Prime Attributes: $\emptyset$

> [!example] Worked Example 2: Single Candidate Key
> Given $R(A, B, C, D, E)$ and $F = \{A \rightarrow B,\; BC \rightarrow D,\; D \rightarrow E\}$:
>
> * **Buckets:**
>   * Essential ($E$): $\{A, C\}$ (LHS-only)
>   * Useless ($U$): $\{E\}$ (RHS-only)
>   * Middle ($M$): $\{B, D\}$
> * **Step 1:** $(AC)^+ = \{A, C, B, D, E\} = R$.
>
> **Result:** $AC$ is the **only** Candidate Key.
> * Prime Attributes: $\{A, C\}$
> * Non-Prime Attributes: $\{B, D, E\}$

---

## 6. Minimal Cover (Canonical Cover, $F_c$)

A **Minimal Cover** (or **Canonical Cover**) of an FD set $F$ is an equivalent set of FDs $F_c$ that has **no redundancies**.

### Conditions for a Minimal Cover
1. Every FD has a **single attribute** on the RHS ($X \rightarrow A$).
2. No FD has an **extraneous (redundant) attribute** on the LHS.
3. No **entire FD** is redundant (removable without changing $F^+$).

### 3-Step Algorithm *(Follow in Exact Order)*

> [!important] Order Matters!
> Always perform **Step 1 (RHS)** $\rightarrow$ **Step 2 (LHS)** $\rightarrow$ **Step 3 (Redundant FDs)**. Doing Step 3 before Step 2 can leave extraneous LHS attributes behind.

#### Step 1: Make Every RHS a Singleton
* Use the **Decomposition** rule to split $X \rightarrow YZ$ into $X \rightarrow Y$ and $X \rightarrow Z$.
* Remove any exact duplicate FDs or trivial FDs (like $A \rightarrow A$).

#### Step 2: Remove Extraneous Attributes from the LHS
* Inspect every FD with **2 or more attributes** on the LHS, e.g., $AB \rightarrow C$.
* To test if $A$ is extraneous:
  * Compute $B^+$ using the current FD set.
  * If $C \in B^+$, then $A$ is **extraneous** $\implies$ replace $AB \rightarrow C$ with $B \rightarrow C$.
* Otherwise, test if $B$ is extraneous by checking whether $C \in A^+$.
* Remove any newly created duplicate FDs.

#### Step 3: Remove Redundant FDs
* For each FD $X \rightarrow A$ in the current set $F$:
  * Temporarily remove $X \rightarrow A$ to form $F' = F - \{X \rightarrow A\}$.
  * Compute $X^+$ using $F'$.
  * If $A \in X^+$, then $X \rightarrow A$ is **redundant** $\implies$ permanently delete it from $F$.

> [!example] Worked Example: Finding a Minimal Cover
> Find a minimal cover for $F = \{A \rightarrow BC,\; B \rightarrow C,\; A \rightarrow B,\; AB \rightarrow C\}$.
>
> **Step 1: Singleton RHS**
> * Split $A \rightarrow BC$ into $A \rightarrow B$ and $A \rightarrow C$.
> * Remove duplicate $A \rightarrow B$.
> * Current set: $\{A \rightarrow B,\; A \rightarrow C,\; B \rightarrow C,\; AB \rightarrow C\}$
>
> **Step 2: Remove Extraneous LHS Attributes**
> * Only $AB \rightarrow C$ has multiple LHS attributes.
> * Test if $A$ is extraneous: compute $B^+ = \{B, C\}$. Since $C \in B^+$, **$A$ is extraneous**.
> * Replace $AB \rightarrow C$ with $B \rightarrow C$ (duplicate of existing $B \rightarrow C$, so drop it).
> * Current set: $\{A \rightarrow B,\; A \rightarrow C,\; B \rightarrow C\}$
>
> **Step 3: Remove Redundant FDs**
> * Test $A \rightarrow B$: Without it, $F' = \{A \rightarrow C,\; B \rightarrow C\}$. $A^+ = \{A, C\}$. $B \notin A^+$ $\implies$ **Keep**.
> * Test $A \rightarrow C$: Without it, $F' = \{A \rightarrow B,\; B \rightarrow C\}$. $A^+ = \{A, B, C\}$. $C \in A^+$ $\implies$ **Drop**.
> * Test $B \rightarrow C$: Without it, $F' = \{A \rightarrow B\}$. $B^+ = \{B\}$. $C \notin B^+$ $\implies$ **Keep**.
>
> **Final Minimal Cover:**
> $$F_c = \{A \rightarrow B,\; B \rightarrow C\}$$

> [!note] Uniqueness
> A minimal cover is **not necessarily unique**. Depending on the order in which you test FDs in Step 3, you may get different—but equally valid—minimal covers.

---

## Quick-Reference Cheat Sheet

| Concept | Core Formula / Rule |
| :--- | :--- |
| **FD Definition** | $t_1[X] = t_2[X] \implies t_1[Y] = t_2[Y]$ |
| **Trivial FD** | $Y \subseteq X$ |
| **Membership Test** | $X \rightarrow Y \in F^+ \iff Y \subseteq X^+$ |
| **Superkey Test** | $K$ is a superkey $\iff K^+ = R$ |
| **Candidate Key** | Minimal superkey (no proper subset has closure $= R$) |
| **Minimal Cover Order** | 1. Singleton RHS $\rightarrow$ 2. Minimize LHS $\rightarrow$ 3. Drop redundant FDs |

---

**Next Chapter:** [[02 - Anomalies & Core Normalization]] *(uses Prime/Non-Prime attributes and FDs to define 1NF, 2NF, 3NF, and BCNF).*

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[04 - Keys in DBMS]] — Super, candidate, primary & alternate keys
- [[01 - Relational Model Fundamentals]] — Relation schemas and mathematical properties
- [[02 - Querying, Filtering & Aggregation]] — Functional dependency rule in SQL GROUP BY
<!-- DBMS-LINKS-END -->
