# Relationships & Constraints in the ER Model

The **Entity-Relationship (ER) Model** is the blueprint of a database. While *entities* represent the "things" in your system (like Students, Courses, or Employees), **relationships** define how those things interact with each other. 

This guide breaks down the four foundational concepts of relationships in DBMS with clear definitions, real-world examples, and visual diagrams.

---

## 1. Relationships and Relationship Sets

### What is a Relationship?
A **Relationship** is an association among two or more individual entities. 
* *Example:* Suppose we have an entity `Rahul` (a Student) and an entity `DBMS-101` (a Course). The fact that *Rahul is enrolled in DBMS-101* is a **relationship**.

### What is a Relationship Set?
A **Relationship Set** is a mathematical set of relationships of the *same type*. Just as an Entity Set groups similar entities together (e.g., all Students), a Relationship Set groups similar relationships together (e.g., all Enrollments).

* **Representation in ER Diagrams:** Represented by a **Diamond** shape connecting Entity Sets (Rectangles).

```text
[ Student ] ─────── < Enrolls > ─────── [ Course ]
```

### Key Concept: Descriptive Attributes
Sometimes, a relationship itself needs to store data that doesn't belong to either entity alone. These are called **Descriptive Attributes**.
* *Example:* In the `Enrolls` relationship between `Student` and `Course`, the `Grade` or `Enrollment_Date` belongs to the relationship itself—not strictly to the student (who has many grades) or the course (which has many students).

---

## 2. Degree of Relationships

The **Degree** of a relationship is the number of entity sets participating in that relationship set. 

### A. Unary (Recursive) Relationship — Degree 1
Only **one** entity set participates in the relationship. An entity relates to another entity of the *same type*.
* *Example:* An `Employee` **manages** another `Employee`. Both the manager and the subordinate belong to the `Employee` entity set.

```text
        ┌───────────┐
        │ Employee  │◄──┐
        └─────┬─────┘   │
              │         │ (Subordinate)
    (Manager) │         │
          < Manages >───┘
```
*(Note: To avoid confusion in unary relationships, we label the lines with **Role Names** like "Manager" and "Subordinate".)*

### B. Binary Relationship — Degree 2
**Two** entity sets participate in the relationship. This is the most common type of relationship in database design.
* *Example:* A `Doctor` **treats** a `Patient`.

```text
[ Doctor ] ─────── < Treats > ─────── [ Patient ]
```

### C. Ternary Relationship — Degree 3
**Three** entity sets participate simultaneously in a single relationship.
* *Example:* A `Supplier` **supplies** a `Part` to a `Project`. All three must be linked together to know *who* supplied *what* to *which* project.

```text
            [ Supplier ]
                 │
[ Part ] ─── < Supplies > ─── [ Project ]
```

### D. N-ary Relationship — Degree N
In general, when $N$ entity sets participate in a relationship, it is called an **N-ary relationship**. (In practice, relationships with a degree higher than 3 are rare and usually broken down into smaller binary relationships for simplicity.)

---

## 3. Cardinality Ratios (Mapping Cardinalities)

**Cardinality Ratio** defines the *maximum* number of relationship instances an entity can participate in. For a binary relationship between Entity Set **A** and Entity Set **B**, there are four possible cardinality ratios:

### 1. One-to-One ($1:1$)
One entity in **A** is associated with *at most one* entity in **B**, and one entity in **B** is associated with *at most one* entity in **A**.
* *Example:* A `Citizen` has **one** `Passport`, and a `Passport` belongs to **one** `Citizen`.

```text
[ Citizen ] ─── 1 ─── < Has > ─── 1 ─── [ Passport ]
```

### 2. One-to-Many ($1:N$)
One entity in **A** can be associated with *multiple (zero or more)* entities in **B**. However, an entity in **B** can be associated with *at most one* entity in **A**.
* *Example:* A `Department` can have **many** `Employees`, but each `Employee` belongs to **one** `Department`.

```text
[ Department ] ─── 1 ─── < Employs > ─── N ─── [ Employee ]
```

### 3. Many-to-One ($N:1$)
The exact reverse of $1:N$. Multiple entities in **A** can be associated with *at most one* entity in **B**, while an entity in **B** can be associated with *many* entities in **A**.
* *Example:* Many `Students` can enroll in **one** primary `Degree Program` (like B.Tech), while that `Degree Program` has many `Students`.

```text
[ Student ] ─── N ─── < Pursues > ─── 1 ─── [ Degree ]
```

### 4. Many-to-Many ($M:N$)
One entity in **A** can be associated with *many* entities in **B**, and one entity in **B** can be associated with *many* entities in **A**.
* *Example:* A `Student` can enroll in **many** `Courses`, and a `Course` can have **many** `Students`.

```text
[ Student ] ─── M ─── < Enrolls > ─── N ─── [ Course ]
```

---

## 4. Participation Constraints

While Cardinality deals with the *maximum* number of relationships, **Participation Constraints** deal with the *minimum* number. It specifies whether the existence of an entity depends on its being related to another entity via the relationship set.

There are two types of participation:

### A. Total Participation (Mandatory)
Every single entity in the entity set **must** participate in *at least one* relationship in the relationship set. There are no "leftover" entities.
* **ER Diagram Notation:** Represented by a **Double Line** (`═══`).
* *Example:* Every `Employee` **must** work for a `Department`. An employee cannot exist in the database without a department.

### B. Partial Participation (Optional)
Some entities in the entity set may **not** participate in any relationship in the relationship set.
* **ER Diagram Notation:** Represented by a **Single Line** (`───`).
* *Example:* Not every `Employee` manages a `Department`. Only a few employees are managers, so the participation of `Employee` in the `Manages` relationship is partial.

```text
[ Employee ] ─── (Partial) ─── < Manages > ═══ (Total) ═══ [ Department ]
```
*(In the example above: Every Department **must** have a Manager [Total], but not every Employee has to be a Manager [Partial].)*

---

## 5. Quick Summary: (Min, Max) Notation

Database designers often combine **Participation** and **Cardinality** using `(min, max)` notation placed next to each entity set:
* `min = 0` means **Partial Participation** (Optional).
* `min = 1` means **Total Participation** (Mandatory).
* `max = 1` means **At most one**.
* `max = N` (or `*`) means **Many**.

> [!warning] Textbook Placement Trap: `(min, max)` vs. Chen `1:N`
> In Elmasri & Navathe's `(min, max)` notation, the pair is placed **next to the entity being constrained**—which is the **opposite side** of Chen's `1:N` labels. For `Department` (1) employs `Employee` (N):
> * **Chen `1:N`:** `[ Department ] ── 1 ── < Employs > ── N ── [ Employee ]`
> * **`(min, max)`:** `[ Department ] ── (0, N) ── < Employs > ── (1, 1) ── [ Employee ]` *(each department has 0 to N employees; each employee works in exactly 1 department).*

| Concept | Question It Answers | Visual Notation |
| :--- | :--- | :--- |
| **Relationship Set** | How are two groups connected? | Diamond shape `< >` |
| **Degree** | How many entity sets are involved? | Count of lines connected to the diamond |
| **Cardinality Ratio** | What is the *maximum* number of links? | `1:1`, `1:N`, `N:1`, `M:N` |
| **Participation** | Is the link *mandatory* or *optional*? | Double line (Total) / Single line (Partial) |

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[02 - Entities and Attributes]] — Entities, entity sets & attribute types
- [[05 - ER Diagrams]] — Drawing relationships and constraints in ER diagrams
- [[06 - Strong Entities and Weak Entities]] — Identifying relationships and total participation
- [[08 - Mapping ER Diagrams to Relational Tables]] — Converting 1:1, 1:N, and M:N relationships to tables
<!-- DBMS-LINKS-END -->
