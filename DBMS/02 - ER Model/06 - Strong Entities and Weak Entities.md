# Strong Entities vs. Weak Entities

In Entity-Relationship (ER) modeling, entities are classified into **Strong Entities** and **Weak Entities** based on whether they can be uniquely identified by their own attributes and whether their existence depends on another entity.

---

## 1. Strong Entity

A **Strong Entity** (also known as a **Regular Entity** or **Owner Entity**) is an entity that has a sufficient Primary Key of its own to uniquely identify each of its instances. Its existence does not depend on any other entity in the database.

### Key Characteristics
* **Primary Key:** Possesses its own unique Primary Key.
* **Independent Existence:** Can exist on its own without being associated with another entity.
* **ER Diagram Notation:** Represented by a **single rectangle**.
* **Relationship Notation:** Connects to other strong entities using a **single diamond** (regular relationship).
* **Participation:** May have either **partial** (optional) or **total** (mandatory) participation in a relationship.

### Example
Consider an `Employee` table:
| Emp_ID (PK) | Emp_Name | Department |
| :--- | :--- | :--- |
| E01 | Aarav | Engineering |
| E02 | Meera | HR |

Here, **`Employee`** is a **Strong Entity** because `Emp_ID` uniquely identifies every employee, and an employee record can exist independently in the system.

---

## 2. Weak Entity

A **Weak Entity** is an entity that **does not** have a sufficient Primary Key of its own to uniquely identify its instances. Its existence depends entirely on a related Strong Entity (known as the **Owner** or **Identifying Entity**).

### Key Characteristics
* **No Primary Key of its Own:** Instead, it has a **Partial Key** (also called a **Discriminator**), which only uniquely identifies weak entities *that belong to the same owner entity*.
* **How it is Uniquely Identified:** Its full Primary Key is a **Composite Key** formed by combining:
  $$\text{Primary Key of Weak Entity} = \text{Primary Key of Owner Entity} + \text{Partial Key (Discriminator)}$$
* **Dependent Existence:** If the Strong (Owner) Entity is deleted, all associated Weak Entities are also deleted (Cascade Delete).
* **ER Diagram Notation:** Represented by a **double rectangle**.
* **Partial Key Notation:** Represented by an oval with a **dashed underline**.
* **Identifying Relationship:** Connected to its Owner Entity via a **double diamond**.
* **Participation Constraint:** A Weak Entity always has **total participation** (represented by a **double line**) in its identifying relationship, because it cannot exist without an owner.

### Example
Consider a `Dependent` (family member) table associated with `Employee`:

| Emp_ID (FK) | Dependent_Name (Partial Key) | Relationship | Age |
| :--- | :--- | :--- | :--- |
| E01 | Rohan | Son | 8 |
| E01 | Priya | Spouse | 32 |
| E02 | Rohan | Son | 5 |

* Why is **`Dependent`** a Weak Entity?
  * Notice that two different employees (`E01` and `E02`) both have a son named `Rohan`.
  * `Dependent_Name` alone cannot uniquely identify a row across the whole table—it is only a **Partial Key (Discriminator)**.
  * To uniquely identify each dependent, we combine the Owner's Primary Key (`Emp_ID`) with the Partial Key (`Dependent_Name`): **`{Emp_ID, Dependent_Name}`**.
  * Also, if Employee `E01` leaves the company and is deleted from the database, their dependent records no longer have a reason to exist.

---

## 3. Side-by-Side Comparison

| Feature | Strong Entity | Weak Entity |
| :--- | :--- | :--- |
| **Existence** | Independent | Dependent on a Strong (Owner) Entity |
| **Primary Key** | Has its own Primary Key | Does not have its own Primary Key; uses a **Partial Key (Discriminator)** |
| **Unique Identification** | Identified by its own Primary Key | Identified by `(Owner's Primary Key + Partial Key)` |
| **ER Symbol (Entity)** | Single Rectangle `[ Entity ]` | Double Rectangle `[[ Entity ]]` |
| **ER Symbol (Relationship)** | Single Diamond `< Rel >` | Double Diamond `<< Identifying Rel >>` |
| **Key Attribute Symbol** | Solid underline (`_Emp_ID_`) | Dashed underline (`- - Dependent_Name - -`) |
| **Participation** | Partial (single line) or Total (double line) | Always **Total** (double line) |
| **Common Examples** | `Student`, `Employee`, `Customer`, `Bank` | `Dependent`, `Loan_Payment`, `Order_Item`, `Room` (in a Building) |

---

## 4. Textual ER Representation

```text
[ Employee ] ──── << Has >> ════ [[ Dependent ]]
   │                                  │
(_Emp_ID_)                   (- - Dependent_Name - -)
(Emp_Name)                        (Age)
```
* `[ Employee ]`: Strong Entity
* `<< Has >>`: Identifying Relationship (Double Diamond)
* `════`: Total Participation (every Dependent must belong to an Employee)
* `[[ Dependent ]]`: Weak Entity (Double Rectangle)
* `(- - Dependent_Name - -)`: Partial Key / Discriminator (Dashed Underline)

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[04 - Keys in DBMS]] — Primary keys, composite keys & foreign keys
- [[08 - Mapping ER Diagrams to Relational Tables]] — Step-by-step relational mapping for weak entities
- [[02 - Relational Constraints & NULLs]] — Cascade delete and referential integrity
<!-- DBMS-LINKS-END -->
