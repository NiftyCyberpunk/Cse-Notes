# Decomposition Properties

> [!abstract] Chapter Goal
> Whenever you split a table $R$ into smaller tables $R_1, R_2, \dots, R_n$ during [[02 - Anomalies & Core Normalization|Anomalies & Core Normalization]], you must verify that the split is **safe**. This chapter covers the two mathematical properties of a good decomposition: **Lossless Join** and **Dependency Preservation**.

---

## 1. Why Check a Decomposition?

A decomposition replaces a relation $R$ with a set of smaller relations $\{R_1, R_2, \dots, R_n\}$ such that:

$$R = R_1 \cup R_2 \cup \dots \cup R_n$$

Splitting a table blindly can cause two serious problems:
1. **Spurious Tuples (Data Corruption):** Joining the split tables back together produces extra, fake rows that never existed in $R$.
2. **Lost Constraints:** You can no longer enforce a business rule (FD) inside a single table—you have to run an expensive join on every `INSERT` or `UPDATE`.

---

## 2. Lossless-Join Decomposition

A decomposition of $R$ into $R_1, R_2, \dots, R_n$ is **lossless** (or **non-additive join**) if joining the decomposed tables back together produces **exactly** the original relation $R$—no missing rows and no extra **spurious tuples**:

$$\pi_{R_1}(r) \bowtie \pi_{R_2}(r) \bowtie \dots \bowtie \pi_{R_n}(r) = r$$

If the join produces extra fake rows ($\supset r$), the decomposition is **lossy** (bad).

> [!warning] Terminology Trap
> "Lossy" does **not** mean data is deleted—it means **extra false rows (spurious tuples)** are generated when you join the tables back together, so you lose *accuracy*.

### Case A: Binary Decomposition ($R \rightarrow R_1, R_2$) — Fast Exam Rule

A split of $R$ into **two** tables $R_1$ and $R_2$ is **lossless** if and only if the **common attribute(s)** $R_1 \cap R_2$ form a **superkey** of at least one of the two tables:

$$(R_1 \cap R_2) \rightarrow R_1 \quad \text{OR} \quad (R_1 \cap R_2) \rightarrow R_2$$

In terms of attribute closure (under $F$):
* Either $(R_1 \cap R_2)^+ \supseteq R_1$, **OR**
* $(R_1 \cap R_2)^+ \supseteq R_2$.

> [!example] Worked Example 1: Lossless vs. Lossy (Binary Split)
> Given $R(A, B, C)$ and $F = \{A \rightarrow B\}$:
>
> **Split 1:** $R_1(A, B)$ and $R_2(A, C)$
> * Common attribute: $R_1 \cap R_2 = \{A\}$.
> * Check closure: $A^+ = \{A, B\}$.
> * Since $R_1 = \{A, B\} \subseteq A^+$, **$A$ is a key for $R_1$**.
> * **Verdict:** **Lossless.**
>
> **Split 2:** $R_1(A, B)$ and $R_2(B, C)$
> * Common attribute: $R_1 \cap R_2 = \{B\}$.
> * Check closure: $B^+ = \{B\}$.
> * Neither $\{A, B\} \subseteq B^+$ nor $\{B, C\} \subseteq B^+$.
> * **Verdict:** **Lossy** (joining on $B$ can create spurious tuples).

---

### Case B: Multi-Table Decomposition ($R \rightarrow R_1, R_2, \dots, R_n$) — The Chase Test

When a relation is split into **3 or more** tables, use the **Chase Algorithm** (tabular method):

1. Create a table with **one column per attribute** in $R$ and **one row per decomposed relation** $R_i$.
2. Fill each cell $(R_i, A_j)$:
   * If attribute $A_j \in R_i$, write **$a_j$** (representing an actual matching value).
   * Otherwise, write **$b_{ij}$** (representing a distinct placeholder value).
3. Repeatedly apply every FD $X \rightarrow Y$ in $F$:
   * Look for two or more rows that have the **exact same symbols** in all columns of $X$.
   * Make their symbols in columns of $Y$ **identical**:
     * If one of the rows has an **$a$-symbol** in that column, change the others to that **$a$-symbol**.
     * Otherwise, change them all to the same **$b$-symbol** (e.g., the lower-numbered one).
4. **Stop** when no more changes can be made, or as soon as one row contains **only $a$-symbols** ($a_1, a_2, \dots, a_m$).
   * **Row of all $a$'s found** $\implies$ **Lossless**.
   * **No row of all $a$'s** $\implies$ **Lossy**.

> [!example] Worked Example 2: Chase Test (3 Tables)
> Given $R(A, B, C, D)$, $F = \{A \rightarrow B,\; B \rightarrow C,\; C \rightarrow D\}$, and decomposition:
> $R_1(A, B)$, $R_2(B, C)$, $R_3(C, D)$.
>
> **Initial Table:**
>
> | | $A$ | $B$ | $C$ | $D$ |
> | :--- | :---: | :---: | :---: | :---: |
> | $R_1(A, B)$ | $a_1$ | $a_2$ | $b_{13}$ | $b_{14}$ |
> | $R_2(B, C)$ | $b_{21}$ | $a_2$ | $a_3$ | $b_{24}$ |
> | $R_3(C, D)$ | $b_{31}$ | $b_{32}$ | $a_3$ | $a_4$ |
>
> **Step 1:** Apply $B \rightarrow C$. Rows $R_1$ and $R_2$ both have **$a_2$** in column $B$. Change $R_1$'s $b_{13}$ to **$a_3$**.
>
> | | $A$ | $B$ | $C$ | $D$ |
> | :--- | :---: | :---: | :---: | :---: |
> | $R_1$ | $a_1$ | $a_2$ | **$a_3$** | $b_{14}$ |
> | $R_2$ | $b_{21}$ | $a_2$ | $a_3$ | $b_{24}$ |
> | $R_3$ | $b_{31}$ | $b_{32}$ | $a_3$ | $a_4$ |
>
> **Step 2:** Apply $C \rightarrow D$. All three rows now have **$a_3$** in column $C$. Change $b_{14}$ and $b_{24}$ to **$a_4$**.
>
> | | $A$ | $B$ | $C$ | $D$ |
> | :--- | :---: | :---: | :---: | :---: |
> | $R_1$ | **$a_1$** | **$a_2$** | **$a_3$** | **$a_4$** |
> | $R_2$ | $b_{21}$ | $a_2$ | $a_3$ | **$a_4$** |
> | $R_3$ | $b_{31}$ | $b_{32}$ | $a_3$ | $a_4$ |
>
> **Verdict:** Row $R_1$ is now all $a$-symbols $(a_1, a_2, a_3, a_4)$ $\implies$ **Lossless Decomposition!**

---

## 3. Dependency Preservation

A decomposition of $R$ with FD set $F$ into $R_1, R_2, \dots, R_n$ is **dependency-preserving** if we can enforce every FD in $F$ by checking **each table individually**—without having to join tables together.

### Formal Definition
Let $F_i$ be the projection of $F^+$ onto $R_i$ (all FDs from $F^+$ whose attributes lie **entirely inside $R_i$**). The decomposition is dependency-preserving if and only if:

$$(F_1 \cup F_2 \cup \dots \cup F_n)^+ = F^+$$

In practice, you only need to check whether **every FD $X \rightarrow Y$ in $F$** is still implied by $F_1 \cup F_2 \cup \dots \cup F_n$.

### Fast Exam Algorithm (Checking if $X \rightarrow Y$ is Preserved)
To test if a specific FD $X \rightarrow Y \in F$ is preserved **without** computing the massive $F^+$:

1. Initialize $\text{result} = X$.
2. Repeat until $\text{result}$ stops growing:
   * For each decomposed relation $R_i$:
     * Compute $t = (\text{result} \cap R_i)^+ \cap R_i$ *(take the attributes in both $\text{result}$ and $R_i$, find their closure under the original $F$, and keep only the newly found attributes that belong to $R_i$)*.
     * Set $\text{result} = \text{result} \cup t$.
3. If **$Y \subseteq \text{result}$**, then $X \rightarrow Y$ is **preserved**. Otherwise, it is **lost**.
4. The decomposition is **dependency-preserving** if **every** FD in $F$ passes this test.

> [!example] Worked Example: Dependency Preservation
> Given $R(A, B, C)$ and $F = \{A \rightarrow B,\; B \rightarrow C,\; C \rightarrow A\}$, test the decomposition:
> $R_1(A, B)$ and $R_2(B, C)$.
>
> * $A \rightarrow B$: Both $A$ and $B$ are in $R_1$ $\implies$ **Preserved directly**.
> * $B \rightarrow C$: Both $B$ and $C$ are in $R_2$ $\implies$ **Preserved directly**.
> * $C \rightarrow A$: Not entirely inside $R_1$ or $R_2$! Let's run the fast check:
>   * Start: $\text{result} = \{C\}$.
>   * With $R_2(B, C)$: $(\{C\} \cap \{B, C\})^+ \cap \{B, C\} = C^+ \cap \{B, C\} = \{A, B, C\} \cap \{B, C\} = \{B, C\}$.
>     * Update: $\text{result} = \{B, C\}$.
>   * With $R_1(A, B)$: $(\{B, C\} \cap \{A, B\})^+ \cap \{A, B\} = B^+ \cap \{A, B\} = \{A, B, C\} \cap \{A, B\} = \{A, B\}$.
>     * Update: $\text{result} = \{A, B, C\}$.
>   * Since $A \in \{A, B, C\}$, **$C \rightarrow A$ IS preserved!** (Indirectly, via $C \rightarrow B$ in $R_2$ and $B \rightarrow A$ in $R_1$.)
>
> **Verdict:** **Dependency-Preserving** (and also Lossless since $R_1 \cap R_2 = \{B\}$ and $B^+ = \{A, B, C\}$).

---

## 4. The Big Comparison: 3NF vs. BCNF

This is one of the most frequently tested facts in DBMS:

| Property | 3NF Decomposition | BCNF Decomposition |
| :--- | :---: | :---: |
| **Lossless-Join Guaranteed?** | **Yes (Always)** | **Yes (Always)** |
| **Dependency Preservation Guaranteed?** | **Yes (Always)** | **No (Not Always)** |
| **Eliminates ALL FD Redundancy?** | Almost (allows rare overlap) | **Yes (Completely)** |
| **Standard Algorithm** | 3NF Synthesis (uses Minimal Cover) | Recursive split on violating FD |

> [!tip] Real-World Rule of Thumb
> * If a **BCNF** decomposition preserves all dependencies, use **BCNF**.
> * If decomposing to BCNF **loses** an important business-rule FD that is too expensive to enforce with joins, stop at **3NF**.

---

## Quick-Reference Cheat Sheet

| Test | What to Check | Verdict Rule |
| :--- | :--- | :--- |
| **Lossless (2 tables)** | $R_1 \cap R_2$ closure | $(R_1 \cap R_2)^+ \supseteq R_1$ **OR** $R_2$ |
| **Lossless (3+ tables)** | Chase Table | At least one row becomes **all $a$-symbols** |
| **Dependency Preserving** | For each $X \rightarrow Y \in F$, check closure inside each $R_i$ | $Y \subseteq \text{result}$ for **every** FD in $F$ |

---

**Previous Chapter:** [[02 - Anomalies & Core Normalization]]
**Next Chapter:** [[04 - Higher Normal Forms & Denormalization]] *(4NF, 5NF, and when real systems break normalization rules).*

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[03 - Relational Algebra]] — Projection and natural join used in lossless-join proofs
<!-- DBMS-LINKS-END -->
