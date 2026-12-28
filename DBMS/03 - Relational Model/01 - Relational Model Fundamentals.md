# The Relational Model (DBMS)

The **Relational Model** is the foundation of modern relational database management systems (RDBMS) like MySQL, PostgreSQL, Oracle, and SQL Server.

---

## 1. The Relational Model

Proposed by **E.F. Codd** in 1970, the Relational Model represents **both data and the relationships between data as simple two-dimensional tables**. Instead of organizing data in complex trees (hierarchical model) or pointer-heavy graphs (network model), every real-world entity is modeled as a table.

### Core Concepts
* **Logical Simplicity:** Entities (such as *Students* or *Courses*) are stored as tables. Relationships are established through shared column values (keys), not physical disk pointers.
* **Data Independence:** It cleanly separates the **logical view** (what the data looks like to users and applications) from the **physical storage** (how bytes are laid out on disk).
* **Declarative Querying:** Users specify *what* data they want (via SQL) rather than *how* to navigate disk structures to find it.

---

## 2. Relations, Tuples, and Attributes

Because the Relational Model is rooted in mathematical set theory, it uses formal terminology for table components:

| Formal Term | Everyday / SQL Term | Definition |
| :--- | :--- | :--- |
| **Relation** | Table | The entire two-dimensional structure containing rows and columns. |
| **Tuple** | Row / Record | A single horizontal entry representing one specific instance of an entity. |
| **Attribute** | Column / Field | A named vertical property describing a characteristic of the entity. |

### Example: `STUDENT` Relation

| Roll_No | Name | Branch | CGPA |
| :--- | :--- | :--- | :--- |
| 101 | Aarav | CSE | 8.9 |
| 102 | Priya | ECE | 9.2 |
| 103 | Rohan | CSE | 8.4 |

* **Relation:** `STUDENT`
* **Tuples:** `(101, Aarav, CSE, 8.9)`, `(102, Priya, ECE, 9.2)`, `(103, Rohan, CSE, 8.4)`
* **Attributes:** `Roll_No`, `Name`, `Branch`, `CGPA`

### Degree and Cardinality
* **Degree (Arity):** The total number of **attributes** (columns) in a relation.
  * For `STUDENT`, the degree is **4**.
* **Cardinality:** The total number of **tuples** (rows) currently in a relation.
  * For `STUDENT`, the cardinality is **3**.

### Mathematical Properties of a Relation
1. **No Duplicate Tuples:** Because a relation is a mathematical *set*, every tuple must be unique (in practice, enforced by a Primary Key).
2. **Tuple Order is Insignificant:** Rearranging the rows does not change the relation.
3. **Attribute Order is Insignificant:** Rearranging the columns does not change the relation, as attributes are referenced by name.
4. **Atomic Values:** Every cell must hold a single, indivisible value—no lists, sets, or nested arrays inside a single cell. This is the core requirement of **First Normal Form (1NF)**.

---

## 3. Domains

A **domain** is the set of all **permitted, atomic values** that an attribute is allowed to take. It combines a data type with optional business or range constraints.

* **Formal Notation:** $\text{dom}(A)$ denotes the domain of attribute $A$.
* **Examples:**
  * $\text{dom}(\text{Roll\_No}) = \mathbb{Z}^+$ (positive integers)
  * $\text{dom}(\text{Branch}) = \{\text{"CSE"}, \text{"ECE"}, \text{"ME"}, \text{"CE"}\}$
  * $\text{dom}(\text{CGPA}) = \{x \in \mathbb{R} \mid 0.0 \le x \le 10.0\}$

### Why Domains Matter
* **Data Integrity:** Domains prevent invalid data from entering the database (e.g., rejecting a `CGPA` of `14.5` or text inside `Roll_No`).
* **Meaningful Comparisons:** Two attributes should only be compared or joined if they share the same domain. Comparing `Student.Roll_No` with `Student.Age` is logically meaningless even though both use integers.

---

## 4. Relational Schema

A **relational schema** is the **blueprint or structure** of a relation. It specifies the relation's name, its attributes, and optionally the domain (data type) of each attribute.

### Standard Notation
$$R(A_1, A_2, A_3, \dots, A_n)$$

* **Simple Notation (Primary Key underlined):**
  STUDENT(<u>`Roll_No`</u>, `Name`, `Branch`, `CGPA`)
* **With Explicit Domains:**
  `STUDENT(Roll_No: INT, Name: VARCHAR(50), Branch: VARCHAR(10), CGPA: DECIMAL(3,2))`

A **Database Schema** is the complete collection of all individual relational schemas in a database (e.g., `STUDENT`, `COURSE`, `ENROLLMENT`).

### Schema vs. Instance

| Feature | Relation Schema (Intension) | Relation Instance (Extension) |
| :--- | :--- | :--- |
| **Definition** | The logical structure/blueprint of the table. | The actual snapshot of tuples at a given moment. |
| **Stability** | Relatively static; rarely changes over time. | Highly dynamic; changes with `INSERT`, `UPDATE`, `DELETE`. |
| **Analogy** | A class definition or empty table header. | The objects/data currently residing in the table. |

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[08 - Mapping ER Diagrams to Relational Tables]] — Deriving relational schemas from ER diagrams
- [[02 - Relational Constraints & NULLs]] — Entity, referential & domain constraints
- [[03 - Relational Algebra]] — Procedural query language over relations
- [[02 - Anomalies & Core Normalization]] — Atomic values (1NF) and schema normalization
<!-- DBMS-LINKS-END -->
