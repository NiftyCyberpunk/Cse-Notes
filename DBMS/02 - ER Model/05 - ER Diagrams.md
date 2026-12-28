# ER Diagrams (Entity-Relationship Diagrams)

An **Entity-Relationship (ER) Diagram** is a high-level conceptual data model used to visually represent the structure of a database. It illustrates the **entities** (objects), their **attributes** (properties), and the **relationships** between them before actually building the database tables.

---

## 1. Core Components of an ER Diagram

There are three fundamental building blocks in an ER diagram:

### A. Entity
An **Entity** is a real-world object, concept, or thing that has an independent existence and can be uniquely identified.
* **Entity Set:** A collection of similar entities (e.g., all students in a university form the `Student` entity set, which eventually becomes a table).
* **Strong Entity:** Has its own Primary Key and does not depend on any other entity for its existence (e.g., `Student`, `Employee`). Represented by a **single rectangle**.
* **Weak Entity:** Does not have a sufficient Primary Key of its own and depends on a Strong Entity (called the identifying/owner entity) to exist (e.g., `Dependent` of an `Employee`). Represented by a **double rectangle**.

### B. Attribute
An **Attribute** is a property or characteristic that describes an entity (e.g., a `Student` entity has attributes like `Name`, `Age`, `Roll_No`). In an ER diagram, attributes are represented by **ovals (ellipses)**.

### C. Relationship
A **Relationship** represents an association between two or more entities (e.g., a `Student` **enrolls in** a `Course`). Represented by a **diamond**.
* **Identifying Relationship:** Connects a Weak Entity to its Strong Entity. Represented by a **double diamond**.

---

## 2. Types of Attributes

| Attribute Type | Description | ER Diagram Notation | Example |
| :--- | :--- | :--- | :--- |
| **Simple (Atomic)** | Cannot be divided further into smaller components. | Single Oval | `Age`, `Gender` |
| **Composite** | Can be divided into smaller sub-attributes. | Oval connected to sub-ovals | `Name` (`First_Name`, `Last_Name`), `Address` |
| **Key Attribute** | Uniquely identifies each entity in an entity set. | Oval with **underlined text** | <u>`Student_ID`</u>, <u>`Roll_No`</u> |
| **Derived** | Value is calculated/derived from another attribute (not usually stored). | **Dashed Oval** | `Age` (derived from `Date_of_Birth`) |
| **Multi-valued** | Can hold multiple values for a single entity instance. | **Double Oval** | `Phone_Number`, `Skills` |

---

## 3. Degree of a Relationship

The **degree** of a relationship is the number of entities participating in it:

1. **Unary (Recursive) Relationship:** An entity is related to itself (Degree = 1).
   * *Example:* An `Employee` *manages* another `Employee`.
2. **Binary Relationship:** Two entities participate in the relationship (Degree = 2). *(Most common)*
   * *Example:* A `Student` *enrolls in* a `Course`.
3. **Ternary Relationship:** Three entities participate simultaneously (Degree = 3).
   * *Example:* A `Doctor` *prescribes* a `Medicine` to a `Patient`.

---

## 4. Cardinality Ratios (Mapping Constraints)

Cardinality specifies the maximum number of relationship instances in which an entity can participate.

1. **One-to-One ($1:1$):**
   * One instance of Entity A is associated with at most one instance of Entity B, and vice versa.
   * *Example:* One `Person` has one `Passport`.
2. **One-to-Many ($1:N$):**
   * One instance of Entity A can be associated with multiple instances of Entity B, but an instance of Entity B belongs to only one instance of Entity A.
   * *Example:* One `Department` employs many `Employees`.
3. **Many-to-One ($M:1$):**
   * Multiple instances of Entity A are associated with one instance of Entity B.
   * *Example:* Many `Students` enroll in one `University`.
4. **Many-to-Many ($M:N$):**
   * Multiple instances of Entity A can be associated with multiple instances of Entity B.
   * *Example:* Many `Students` enroll in many `Courses`.

---

## 5. Participation Constraints

Participation constraints define whether the existence of an entity depends on it being related to another entity via the relationship type:

* **Total Participation (Mandatory):** Every entity in the entity set must participate in at least one relationship.
  * *Notation:* **Double line** connecting the entity to the relationship.
  * *Example:* Every `Student` must be enrolled in at least one `Course` (no student can exist without a course).
* **Partial Participation (Optional):** Some entities in the entity set may not participate in any relationship.
  * *Notation:* **Single line** connecting the entity to the relationship.
  * *Example:* Not every `Employee` manages a `Department`.

---

## 6. Quick Reference: Chen Notation Symbols

```
[ Entity ]              -> Strong Entity (Rectangle)
[[ Weak Entity ]]       -> Weak Entity (Double Rectangle)
< Relationship >        -> Relationship (Diamond)
<< Identifying Rel >>   -> Identifying Relationship (Double Diamond)
( Attribute )           -> Simple Attribute (Oval)
(( Multi-valued ))      -> Multi-valued Attribute (Double Oval)
( - - Derived - - )     -> Derived Attribute (Dashed Oval)
( _Key_ )                  -> Key Attribute (Underlined Text inside Oval)
────────                -> Partial Participation (Single Line)
════════                -> Total Participation (Double Line)
```

---

## 7. Example Scenario: University Management System

* **Entities:**
  * `Student` (`Student_ID` [Key], `Name` [Composite: `First_Name`, `Last_Name`], `DOB`, `Age` [Derived], `Phone` [Multi-valued])
  * `Course` (`Course_ID` [Key], `Course_Name`, `Credits`)
  * `Department` (`Dept_ID` [Key], `Dept_Name`)
* **Relationships:**
  * `Student` **enrolls in** `Course` ($M:N$ — A student takes multiple courses; a course has multiple students).
  * `Department` **offers** `Course` ($1:N$ — One department offers many courses; each course belongs to one department).

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[02 - Entities and Attributes]] — Attribute classifications & notations
- [[03 - Relationships & Constraints in the ER Model]] — Degrees, cardinality & participation
- [[06 - Strong Entities and Weak Entities]] — Weak entities and partial keys
- [[07 - Extended ER (EER) Model]] — Generalization, specialization & aggregation
- [[08 - Mapping ER Diagrams to Relational Tables]] — Turning ER diagrams into SQL tables
<!-- DBMS-LINKS-END -->
