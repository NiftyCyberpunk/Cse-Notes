# Relational Algebra

**Relational Algebra** is a **procedural query language** that forms the theoretical foundation of SQL and relational database query engines. It takes one or two relations as input and produces a new relation as output—a property known as **closure**, which allows operations to be nested into complex expressions.

Operations are grouped into two categories:
* **Fundamental (Basic) Operations:** Selection ($\sigma$), Projection ($\pi$), Union ($\cup$), Set Difference ($-$), Cartesian Product ($\times$), and Rename ($\rho$).
* **Derived (Extended) Operations:** Joins ($\bowtie$), Intersection ($\cap$), and Division ($\div$) — these can be expressed using combinations of the fundamental operations.

---

### Sample Relations Used in Examples

**`STUDENT`**

| Roll_No | Name | Branch | CGPA |
| :--- | :--- | :--- | :--- |
| 101 | Aarav | CSE | 8.9 |
| 102 | Priya | ECE | 9.2 |
| 103 | Rohan | CSE | 7.5 |

**`ENROLLMENT`**

| Roll_No | Course_ID |
| :--- | :--- |
| 101 | CS101 |
| 101 | CS102 |
| 102 | CS101 |

---

## 1. Selection ($\sigma$)

The **Selection** operation filters **tuples (rows)** from a relation that satisfy a given predicate (condition). It performs a *horizontal* partition of the table.

* **Type:** Unary (operates on a single relation).
* **Syntax:**
  $$\sigma_{p}(R)$$
  where $p$ is the selection predicate (using comparison operators $=, \neq, <, \le, >, \ge$ and logical connectives $\land, \lor, \neg$) and $R$ is the relation.
* **Properties:**
  * Commutative: $\sigma_{p_1}(\sigma_{p_2}(R)) = \sigma_{p_2}(\sigma_{p_1}(R))$
  * Degree of output = Degree of $R$.
  * Cardinality of output $\le$ Cardinality of $R$.

### Example
Find all students in the `CSE` branch with `CGPA > 8.0`:
$$\sigma_{\text{Branch} = \text{'CSE'} \land \text{CGPA} > 8.0}(\text{STUDENT})$$

| Roll_No | Name | Branch | CGPA |
| :--- | :--- | :--- | :--- |
| 101 | Aarav | CSE | 8.9 |

* **SQL Equivalent:** `SELECT * FROM STUDENT WHERE Branch = 'CSE' AND CGPA > 8.0;`

---

## 2. Projection ($\pi$)

The **Projection** operation selects specific **attributes (columns)** from a relation and discards the rest. It performs a *vertical* partition of the table.

* **Type:** Unary.
* **Syntax:**
  $$\pi_{A_1, A_2, \dots, A_k}(R)$$
* **Properties:**
  * **Duplicate Elimination:** Because relations are mathematical sets, $\pi$ automatically removes duplicate tuples from the result (unlike SQL's `SELECT`, which requires `DISTINCT`).
  * Not commutative in general ($\pi_B(\pi_A(R))$ is only valid if $B \subseteq A$, in which case $\pi_B(\pi_A(R)) = \pi_B(R)$).
  * Degree of output = $k$ (number of projected attributes).

### Example
Get the unique branches from `STUDENT`:
$$\pi_{\text{Branch}}(\text{STUDENT})$$

| Branch |
| :--- |
| CSE |
| ECE |

* **SQL Equivalent:** `SELECT DISTINCT Branch FROM STUDENT;`

---

## 3. Union ($\cup$)

The **Union** operation combines all tuples from two relations $R$ and $S$, eliminating duplicates.

* **Type:** Binary.
* **Syntax:**
  $$R \cup S$$
* **Union Compatibility (Mandatory Requirement):**
  1. $R$ and $S$ must have the **same degree** (same number of attributes).
  2. Corresponding attributes must have **compatible domains**.
* **Properties:** Commutative ($R \cup S = S \cup R$) and Associative.

### Example
Combine student names from `CSE_STUDENTS` and `SPORTS_TEAM`:
$$\pi_{\text{Name}}(\text{CSE\_STUDENTS}) \cup \pi_{\text{Name}}(\text{SPORTS\_TEAM})$$

* **SQL Equivalent:** `SELECT Name FROM CSE_STUDENTS UNION SELECT Name FROM SPORTS_TEAM;`

---

## 4. Set Difference ($-$)

The **Set Difference** operation returns tuples that exist in the first relation $R$ **but not** in the second relation $S$.

* **Type:** Binary (requires **Union Compatibility**).
* **Syntax:**
  $$R - S$$
* **Properties:**
  * **Not Commutative:** $R - S \neq S - R$ in general.

### Example
Find students who are **not** enrolled in any course:
$$\pi_{\text{Roll\_No}}(\text{STUDENT}) - \pi_{\text{Roll\_No}}(\text{ENROLLMENT})$$

| Roll_No |
| :--- |
| 103 |

* **SQL Equivalent:** `SELECT Roll_No FROM STUDENT EXCEPT SELECT Roll_No FROM ENROLLMENT;` *(or `MINUS` in Oracle).*

---

## 5. Cartesian Product ($\times$)

The **Cartesian Product** (or Cross Product) combines **every tuple** of relation $R$ with **every tuple** of relation $S$.

* **Type:** Binary (no union compatibility required).
* **Syntax:**
  $$R \times S$$
* **Result Size:**
  * **Degree:** $\text{deg}(R) + \text{deg}(S)$
  * **Cardinality:** $|R| \times |S|$
* **Note:** On its own, $\times$ produces many meaningless combinations. It is primarily used as a building block for **Joins** (by applying $\sigma$ right after $\times$). If both relations share an attribute name (e.g., `Roll_No`), it is disambiguated as `R.Roll_No` and `S.Roll_No`.

* **SQL Equivalent:** `SELECT * FROM STUDENT CROSS JOIN ENROLLMENT;`

---

## 6. Rename ($\rho$)

The **Rename** operation assigns a new name to a relation, its attributes, or both. This is essential when performing **self-joins** (joining a table with itself) or resolving attribute naming conflicts.

* **Type:** Unary.
* **Syntax:**
  * Rename relation $R$ to $X$: $\rho_{X}(R)$
  * Rename relation $R$ to $X$ and its attributes to $B_1, B_2, \dots, B_n$:
    $$\rho_{X(B_1, B_2, \dots, B_n)}(R)$$

### Example
Rename `STUDENT` to `S` with attributes `(ID, SName, Dept, Score)`:
$$\rho_{S(\text{ID}, \text{SName}, \text{Dept}, \text{Score})}(\text{STUDENT})$$

* **SQL Equivalent:** `SELECT Roll_No AS ID, Name AS SName FROM STUDENT AS S;`

---

## 7. Joins ($\bowtie$)

A **Join** combines related tuples from two relations into a single tuple based on a matching condition. Formally, a join is a **Cartesian Product followed by a Selection**.

### A. Theta Join ($\bowtie_{\theta}$)
Joins two relations based on any arbitrary condition $\theta$ (using $=, <, >, \le, \ge, \neq$).
$$R \bowtie_{\theta} S = \sigma_{\theta}(R \times S)$$

### B. Equi Join
A special case of Theta Join where the condition $\theta$ uses **only the equality operator ($=$)**. Duplicate join columns remain in the output.

### C. Natural Join ($\bowtie$)
A special case of Equi Join that automatically matches tuples on **all attributes with the same name** in both relations, and **removes duplicate columns** in the result.
$$\text{STUDENT} \bowtie \text{ENROLLMENT}$$

| Roll_No | Name | Branch | CGPA | Course_ID |
| :--- | :--- | :--- | :--- | :--- |
| 101 | Aarav | CSE | 8.9 | CS101 |
| 101 | Aarav | CSE | 8.9 | CS102 |
| 102 | Priya | ECE | 9.2 | CS101 |

*(Notice that Rohan `103` is excluded because he has no matching row in `ENROLLMENT`.)*

### D. Outer Joins
Outer joins preserve unmatched tuples by padding missing attribute values with `NULL`:
1. **Left Outer Join ($R \text{ ⟕ } S$):** Keeps all tuples from the **left** relation $R$; unmatched right attributes become `NULL`.
2. **Right Outer Join ($R \text{ ⟖ } S$):** Keeps all tuples from the **right** relation $S$; unmatched left attributes become `NULL`.
3. **Full Outer Join ($R \text{ ⟗ } S$):** Keeps all tuples from **both** relations; unmatched attributes on either side become `NULL`.

---

## 8. Intersection ($\cap$)

The **Intersection** operation returns only the tuples that appear in **both** relations $R$ and $S$.

* **Type:** Binary (requires **Union Compatibility**).
* **Syntax:**
  $$R \cap S$$
* **Derived Definition (using Set Difference):**
  $$R \cap S = R - (R - S)$$
* **Properties:** Commutative ($R \cap S = S \cap R$) and Associative.

### Example
Find `Roll_No` of students who are present in both `STUDENT` and `ENROLLMENT`:
$$\pi_{\text{Roll\_No}}(\text{STUDENT}) \cap \pi_{\text{Roll\_No}}(\text{ENROLLMENT})$$

| Roll_No |
| :--- |
| 101 |
| 102 |

* **SQL Equivalent:** `SELECT Roll_No FROM STUDENT INTERSECT SELECT Roll_No FROM ENROLLMENT;`

---

## 9. Division ($\div$)

The **Division** operation is used for **"for all"** queries—finding tuples in relation $R$ that are associated with **every** tuple in relation $S$.

* **Type:** Binary.
* **Requirement:** The attributes of $S$ must be a **proper subset** of the attributes of $R$ (i.e., $\text{schema}(S) \subset \text{schema}(R)$).
* **Syntax:**
  $$R \div S$$
* **Result:** Contains attributes $(R - S)$ where each returned tuple $t$, when paired with *every* tuple $s \in S$, exists in $R$.
* **Derived Definition (using Fundamental Operations):**
  Let $X = R - S$. Then:
  $$R \div S = \pi_{X}(R) - \pi_{X}\big((\pi_{X}(R) \times S) - R\big)$$

### Example
Let `ALL_COURSES` be:

| Course_ID |
| :--- |
| CS101 |
| CS102 |

Find the `Roll_No` of students enrolled in **all** courses listed in `ALL_COURSES`:
$$\text{ENROLLMENT} \div \text{ALL\_COURSES}$$

| Roll_No |
| :--- |
| 101 |

*(Only `101` is enrolled in both `CS101` and `CS102`; `102` is only enrolled in `CS101`.)*

---

## Quick Reference Summary

| Operation | Symbol | Category | Key Purpose |
| :--- | :--- | :--- | :--- |
| **Selection** | $\sigma_{p}(R)$ | Fundamental | Filters rows based on a condition. |
| **Projection** | $\pi_{A}(R)$ | Fundamental | Selects specific columns (removes duplicates). |
| **Union** | $R \cup S$ | Fundamental | Combines rows from both tables (union-compatible). |
| **Set Difference** | $R - S$ | Fundamental | Rows in $R$ but not in $S$ (union-compatible). |
| **Cartesian Product** | $R \times S$ | Fundamental | Pairs every row of $R$ with every row of $S$. |
| **Rename** | $\rho_{X}(R)$ | Fundamental | Renames a relation and/or its attributes. |
| **Join** | $R \bowtie S$ | Derived | Combines related rows from two tables. |
| **Intersection** | $R \cap S$ | Derived | Rows common to both $R$ and $S$. |
| **Division** | $R \div S$ | Derived | Finds rows in $R$ matching **all** rows in $S$. |

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[04 - Relational Calculus]] — Declarative counterpart (Codd's Theorem)
- [[03 - Joins & Set Operations]] — SQL equivalents of joins, UNION, INTERSECT & EXCEPT
- [[01 - Query Processing Architecture & Query Plans]] — How SQL translates into relational algebra trees
- [[02 - Logical Optimization & Query Rewriting]] — Algebraic equivalence rules & pushdown optimizations
<!-- DBMS-LINKS-END -->
