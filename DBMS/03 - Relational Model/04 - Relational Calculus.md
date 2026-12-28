# Relational Calculus

**Relational Calculus** is a **non-procedural (declarative) query language** rooted in **First-Order Predicate Logic**. Unlike Relational Algebra—which tells the DBMS *how* to compute a result step-by-step—Relational Calculus only specifies ***what* data to retrieve**, leaving the execution strategy to the query optimizer.

Relational Calculus comes in two main flavors:
1. **Tuple Relational Calculus (TRC):** Variables represent entire **tuples (rows)**.
2. **Domain Relational Calculus (DRC):** Variables represent individual **domain values (attribute/column values)**.

> **Codd's Theorem:** Relational Algebra, Safe Tuple Relational Calculus, and Safe Domain Relational Calculus all have the exact same **expressive power**—any query expressible in one can be expressed in the others.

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

## 1. Tuple Relational Calculus (TRC)

In **Tuple Relational Calculus**, queries are expressed by describing the properties of the **tuples** we want in the output. SQL is heavily inspired by TRC.

### General Syntax
$$\{ t \mid P(t) \}$$
* $t$: A **tuple variable** representing a row in the resulting relation.
* $P(t)$: A **predicate (formula)** that evaluates to `TRUE` or `FALSE` for tuple $t$.
* **Meaning:** *"The set of all tuples $t$ such that predicate $P(t)$ is true."*

To project specific attributes of $t$, we write:
$$\{ t.A_1, t.A_2 \mid P(t) \}$$

### Building Blocks of TRC Formulas
1. **Atoms (Basic Conditions):**
   * **Range / Membership:** $t \in R$ (tuple $t$ belongs to relation $R$).
   * **Comparison between attributes:** $t.A \ \theta \ s.B$, where $\theta \in \{=, \neq, <, \le, >, \ge\}$.
   * **Comparison with a constant:** $t.A \ \theta \ c$ (e.g., $t.\text{CGPA} > 8.0$).
2. **Logical Connectives:**
   * $\land$ (AND), $\lor$ (OR), $\neg$ (NOT), $\implies$ (IMPLIES).
3. **Quantifiers:**
   * **Existential Quantifier ($\exists$):** $\exists s \in R \ (P(s))$ — *"There exists at least one tuple $s$ in $R$ such that $P(s)$ is true."*
   * **Universal Quantifier ($\forall$):** $\forall s \in R \ (P(s))$ — *"For every tuple $s$ in $R$, $P(s)$ is true."*

> **Free vs. Bound Variables:** A variable inside the scope of a quantifier ($\exists$ or $\forall$) is a **bound variable**. A variable not bound by any quantifier is a **free variable**—the result tuple variable $t$ on the left of $\mid$ must be the only free variable in $P(t)$.

### Worked TRC Examples

**1. Selection:** Find all students in the `CSE` branch with `CGPA > 8.0`.
$$\{ t \mid t \in \text{STUDENT} \land t.\text{Branch} = \text{'CSE'} \land t.\text{CGPA} > 8.0 \}$$

**2. Projection:** Find the `Name` and `CGPA` of all students with `CGPA >= 9.0`.
$$\{ t.\text{Name}, t.\text{CGPA} \mid t \in \text{STUDENT} \land t.\text{CGPA} \ge 9.0 \}$$

**3. Join (using $\exists$):** Find the `Name` of all students enrolled in course `'CS101'`.
$$\{ s.\text{Name} \mid s \in \text{STUDENT} \land \exists e \in \text{ENROLLMENT} \ (e.\text{Roll\_No} = s.\text{Roll\_No} \land e.\text{Course\_ID} = \text{'CS101'}) \}$$

**4. Set Difference (using $\neg \exists$):** Find the `Name` of students who are **not** enrolled in any course.
$$\{ s.\text{Name} \mid s \in \text{STUDENT} \land \neg \exists e \in \text{ENROLLMENT} \ (e.\text{Roll\_No} = s.\text{Roll\_No}) \}$$

**5. Division / "For All" Query (using $\forall$ and $\implies$):** Find the `Name` of students enrolled in **all** courses listed in `ALL_COURSES`.
$$\{ s.\text{Name} \mid s \in \text{STUDENT} \land \forall c \in \text{ALL\_COURSES} \ (\exists e \in \text{ENROLLMENT} \ (e.\text{Roll\_No} = s.\text{Roll\_No} \land e.\text{Course\_ID} = c.\text{Course\_ID})) \}$$

---

## 2. Domain Relational Calculus (DRC)

In **Domain Relational Calculus**, variables do not represent whole rows; instead, they represent **single attribute values** drawn from the **domains** of the attributes. Query-by-Example (QBE) is based on DRC.

### General Syntax
$$\{ \langle x_1, x_2, \dots, x_n \rangle \mid P(x_1, x_2, \dots, x_n) \}$$
* $x_1, x_2, \dots, x_n$: **Domain variables** representing the output attribute values.
* $P(x_1, x_2, \dots, x_n)$: A **formula** built from domain atoms, logical connectives, and quantifiers.

### Building Blocks of DRC Formulas
1. **Atoms:**
   * **Relation Membership:** $\langle x_1, x_2, \dots, x_k \rangle \in R$ (meaning the tuple formed by values $x_1, \dots, x_k$ exists in relation $R$).
   * **Comparison:** $x \ \theta \ y$ or $x \ \theta \ c$, where $\theta \in \{=, \neq, <, \le, >, \ge\}$.
2. **Logical Connectives & Quantifiers:** Same as TRC ($\land, \lor, \neg, \exists, \forall$), except quantifiers bind **domain variables** (e.g., $\exists r, b, c$).

### Worked DRC Examples

**1. Selection:** Find all students in the `CSE` branch with `CGPA > 8.0`.
$$\{ \langle r, n, b, c \rangle \mid \langle r, n, b, c \rangle \in \text{STUDENT} \land b = \text{'CSE'} \land c > 8.0 \}$$

**2. Projection:** Find the `Name` and `CGPA` of all students with `CGPA >= 9.0`.
$$\{ \langle n, c \rangle \mid \exists r, b \ (\langle r, n, b, c \rangle \in \text{STUDENT} \land c \ge 9.0) \}$$
*(Notice that unused attributes `Roll_No` ($r$) and `Branch` ($b$) are existentially quantified.)*

**3. Join:** Find the `Name` of all students enrolled in course `'CS101'`.
$$\{ \langle n \rangle \mid \exists r, b, c \ (\langle r, n, b, c \rangle \in \text{STUDENT} \land \langle r, \text{'CS101'} \rangle \in \text{ENROLLMENT}) \}$$
*(Notice how using the same variable $r$ in both relations automatically performs the join on `Roll_No`!)*

**4. Set Difference:** Find the `Name` of students who are **not** enrolled in any course.
$$\{ \langle n \rangle \mid \exists r, b, c \ (\langle r, n, b, c \rangle \in \text{STUDENT} \land \neg \exists cid \ (\langle r, cid \rangle \in \text{ENROLLMENT})) \}$$

---

## 3. Safety of Expressions (Safe vs. Unsafe Queries)

A major theoretical concern in Relational Calculus is that it is possible to write a syntactically valid query that returns an **infinite number of tuples**.

### Example of an Unsafe Query
$$\{ t \mid \neg (t \in \text{STUDENT}) \}$$
This asks for *"every possible tuple in the universe that is NOT in `STUDENT`."* Because there are infinitely many such tuples, this query is **unsafe** and cannot be evaluated by a real DBMS.

### Definition of a Safe Expression
Let $\text{dom}(P)$ be the **domain of formula $P$**—the finite set of all values that appear either:
1. Explicitly as constants in $P$, or
2. In any relation referenced by $P$.

An expression $\{ t \mid P(t) \}$ (or its DRC equivalent) is **safe** if every value that appears in the result is guaranteed to come from $\text{dom}(P)$ (ensuring a **finite** result).

---

## 4. Key Comparisons

### Tuple Relational Calculus (TRC) vs. Domain Relational Calculus (DRC)

| Feature | Tuple Relational Calculus (TRC) | Domain Relational Calculus (DRC) |
| :--- | :--- | :--- |
| **Variables Represent** | Entire tuples (rows) of a relation. | Individual attribute values (domains). |
| **Attribute Access** | Dot notation (e.g., $t.\text{Name}$). | Positional notation (e.g., $\langle r, n, b, c \rangle$). |
| **Filtering & Joining** | Explicit equality conditions ($e.\text{Roll\_No} = s.\text{Roll\_No}$). | Reusing the same domain variable ($r$) across relations. |
| **Real-World Influence** | **SQL** | **QBE (Query-by-Example)** |

### Relational Algebra vs. Relational Calculus

| Feature | Relational Algebra | Relational Calculus |
| :--- | :--- | :--- |
| **Paradigm** | **Procedural** (specifies *how* to get data). | **Non-Procedural / Declarative** (specifies *what* data to get). |
| **Order of Operations** | Explicitly defined by the query. | Not specified; decided by the DBMS optimizer. |
| **Theoretical Basis** | Set Theory & Algebraic operators. | First-Order Predicate Logic. |
| **Expressive Power** | Equivalent to Safe TRC and Safe DRC. | Equivalent to Relational Algebra (when safe). |
| **Primary Use in DBMS** | Internal query execution plans & optimization. | High-level declarative query languages (SQL). |

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[03 - Relational Algebra]] — Procedural counterpart & division equivalence
- [[02 - Querying, Filtering & Aggregation]] — Declarative SQL querying inspired by TRC
- [[04 - Subqueries & Predicate Operators]] — EXISTS / NOT EXISTS mirroring existential quantifiers
<!-- DBMS-LINKS-END -->
