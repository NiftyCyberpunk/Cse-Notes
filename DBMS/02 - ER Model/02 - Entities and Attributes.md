# 1. Entity, Entity Set, and Attributes

In the **Entity-Relationship (ER) Model**—which is used during the conceptual design phase of a database—we represent the real world using three foundational building blocks: **Entities**, **Entity Sets**, and **Attributes**.

---

## 1.1 Entity
An **Entity** is a specific, distinguishable real-world object, person, place, event, or concept about which we want to store data. Every entity has an independent existence and can be uniquely identified from other objects.

Entities are generally classified into two categories:
* **Tangible (Physical) Entity:** Something you can physically touch or see.
  * *Examples:* A specific student (`Rahul Sharma`), a specific car (`MH-12-AB-1234`), a book on a shelf.
* **Intangible (Conceptual) Entity:** Something that exists only conceptually or logically.
  * *Examples:* A bank account (`Acc #90812`), a university course (`CS101`), a flight reservation, a job role.

### Strong vs. Weak Entities
* **Strong Entity:** Has its own unique identifier ([[04 - Keys in DBMS#3. Primary Key|Primary Key]]) and can exist independently of other entities. *(Example: `Student` with `Student_ID`).*
* **Weak Entity:** Does not have enough attributes to form a primary key of its own and depends on a Strong Entity (called its *owner* or *identifying entity*) to exist. *(Example: `Dependent` of an employee—if the employee is deleted, their dependent record makes no sense on its own).*
* For a deeper dive, see [[06 - Strong Entities and Weak Entities|Strong and Weak Entities]]

---

## 1.2 Entity Set (or Entity Type)
An **Entity Set** is a collection or group of similar entities that share the exact same properties (attributes).

* Think of an **Entity Set** as the **blueprint/table** (`STUDENT`), and each **Entity** as a **single row/instance** inside that table.
* **Example:**
  * **Entity Set:** `EMPLOYEES` (all employees working in a company).
  * **Entities:** `{Emp_101: Ananya}`, `{Emp_102: Vikram}`, `{Emp_103: Priya}`.

> **ER Diagram Notation:** An Entity Set is represented by a **Rectangle** (a **Double Rectangle** for a Weak Entity Set).

---

## 1.3 Attributes
**Attributes** are the properties, characteristics, or descriptive pieces of information that describe an entity.

* In a relational database table, **attributes become the columns**, and the specific values held by each entity fill the cells of a row.
* **Domain:** Every attribute has a **domain** (the set of valid/allowed values it can take). For example, the domain of `Age` might be positive integers from `0` to `120`.
* **Example:** For the entity set `STUDENT`, possible attributes include `Student_ID`, `Name`, `Date_of_Birth`, `Email`, and `Phone_Number`.

> **ER Diagram Notation:** An Attribute is represented by an **Oval (Ellipse)** connected to its Entity Set with a straight line.

---

# 2. Types of Attributes

Not all attributes behave the same way. In ER modeling, attributes are classified into **6 main types** based on their structure, value count, and how their values are obtained.

## 2.1 Simple (Atomic) Attribute
* **Definition:** An attribute that cannot be divided any further into smaller, meaningful sub-parts.
* **Examples:** `Age`, `Gender`, `Roll_Number`, `Salary`.
* **ER Diagram Notation:** Single Oval.

## 2.2 Composite Attribute
* **Definition:** An attribute that can be split into two or more smaller, meaningful sub-attributes (which may themselves be simple or composite).
* **Examples:**
  * `Full_Name` $\rightarrow$ `First_Name`, `Middle_Name`, `Last_Name`
  * `Address` $\rightarrow$ `Street`, `City`, `State`, `Pincode`
* **Why it matters:** Splitting `Address` allows the database to easily filter queries like *"Find all customers in Mumbai"* without scanning a messy text string.
* **ER Diagram Notation:** An Oval branching out into smaller connected Ovals.

## 2.3 Single-Valued Attribute
* **Definition:** An attribute that can hold **only one** value for a particular entity at any given time.
* **Examples:** `Date_of_Birth`, `Aadhaar_Number` / `SSN`, `Blood_Group`.
* **ER Diagram Notation:** Single Oval.

## 2.4 Multi-Valued Attribute
* **Definition:** An attribute that can hold **more than one** value for a single entity at the same time.
* **Examples:**
  * `Phone_Numbers` (a person can have a personal number and a work number).
  * `Skills` (a developer can know C++, SQL, and Java).
  * `Email_Addresses`.
* **Relational Mapping Note:** In a relational table, multi-valued attributes cannot be stored in a single column cleanly (it violates First Normal Form / 1NF), so they are usually moved into a **separate table**.
* **ER Diagram Notation:** **Double Oval**.

## 2.5 Stored vs. Derived Attributes
* **Stored Attribute:** An attribute whose value is physically stored in the database and cannot be automatically calculated from other attributes.
  * *Examples:* `Date_of_Birth`, `Join_Date`, `Base_Price`.
  * *ER Diagram Notation:* Single solid Oval.
* **Derived Attribute:** An attribute whose value is **dynamically calculated (derived)** from one or more stored attributes rather than stored permanently.
  * *Examples:*
    * `Age` (derived from `Current_Date - Date_of_Birth`)
    * `Total_Experience` (derived from `Current_Date - Join_Date`)
    * `Total_Bill` (derived from `Quantity × Unit_Price`)
  * *Why it matters:* Avoids data inconsistency (e.g., `Age` automatically updates every year without manual edits).
  * *ER Diagram Notation:* **Dashed (Dotted) Oval**.

## 2.6 Key Attribute
* **Definition:** An attribute (or combination of attributes) that **uniquely identifies** each entity within an entity set. No two entities in the set can have the same value for a key attribute.
* **Examples:** `Student_ID`, `Employee_Code`, `ISBN` (for books), `Vehicle_Number`.
* **ER Diagram Notation:** Oval with the **attribute name underlined** (e.g. `Student_ID`).

---

## Bonus: Special Note on `NULL` Values
Sometimes an attribute does not have a value for a specific entity. In DBMS, this is represented as **`NULL`**, which means one of three things:
1. **Not Applicable:** (e.g., `Apartment_Number` for someone living in an independent house).
2. **Unknown (Missing):** (e.g., `Date_of_Birth` exists, we just don't know it yet).
3. **Not Existing:** (e.g., `Middle_Name` for someone who doesn't have one).

---

## Quick Reference Summary Table

| Attribute Type | Can it be split? | Number of values per entity | Stored physically? | ER Diagram Notation | Classic Example |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Simple (Atomic)** | No | Usually 1 | Yes | Single Oval | `Gender`, `Roll_No` |
| **Composite** | Yes | Usually 1 (group) | Sub-parts stored | Oval with sub-ovals | `Name`, `Address` |
| **Single-Valued** | Depends | At most 1 (0 or 1) | Yes | Single Oval | `DOB`, `Blood_Group` |
| **Multi-Valued** | Depends | 0 or more (Many) | Yes (separate table) | **Double Oval** | `Phone_Numbers`, `Skills` |
| **Derived** | No | Usually 1 | No (calculated) | **Dashed Oval** | `Age`, `Total_Salary` |
| **Key** | Sometimes | Exactly 1 (Unique) | Yes | **Underlined** text | <u>`Student_ID`</u>, <u>`ISBN`</u> |

---

## How It All Maps to a Database Table

Imagine an Entity Set **`STUDENT`**:

| <u>`Student_ID`</u> *(Key)* | `First_Name` *(Composite part)* | `Last_Name` *(Composite part)* | `DOB` *(Stored, Single)* | `Age` *(Derived)* |
| :--- | :--- | :--- | :--- | :--- |
| **S101** | Aarav | Mehta | 2004-05-12 | *22* |
| **S102** | Sneha | Rao | 2003-11-20 | *23* |

* **Each row** (`S101`, `S102`) is an **Entity**.
* **The entire table** (`STUDENT`) is an **Entity Set**.
* **Each column** is an **Attribute**.

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[03 - Relationships & Constraints in the ER Model]] — Connecting entities with relationships & constraints
- [[05 - ER Diagrams]] — Visual Chen notation for entities and attributes
- [[02 - Relational Constraints & NULLs]] — How NULL values behave in relational 3-valued logic
- [[02 - Anomalies & Core Normalization]] — Why multi-valued attributes violate 1NF
<!-- DBMS-LINKS-END -->
