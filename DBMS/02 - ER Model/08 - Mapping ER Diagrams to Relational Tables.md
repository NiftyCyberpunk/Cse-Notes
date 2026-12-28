# Mapping ER Diagrams to Relational Tables

Converting a conceptual **Entity-Relationship (ER) Diagram** into a logical **Relational Database Schema** (a set of tables with primary and foreign keys) follows a standard set of rules. This process ensures that all entities, attributes, relationships, and constraints are accurately preserved in the final database.

---

## Step 1: Mapping Strong Entities

For each **Strong Entity**, create a separate table (relation).
* Include all **simple attributes** as columns.
* For **composite attributes**, include only their simple component attributes as separate columns (do not create a column for the parent composite attribute).
* Choose the entity's key attribute as the **Primary Key (PK)** of the table.

**Example:**
* Entity `Student` with attributes: `Student_ID`, `Name` (`First_Name`, `Last_Name`), `Email`.
* **Resulting Table:**
  ```text
  Student (Student_ID [PK], First_Name, Last_Name, Email)
  ```

---

## Step 2: Mapping Weak Entities

For each **Weak Entity**, create a separate table.
* Include all simple attributes (and simple components of composite attributes) of the weak entity.
* Add the **Primary Key** of the owning (strong) entity as a **Foreign Key (FK)**.
* The **Primary Key** of the weak entity table is a **Composite Key** consisting of:
  $$\text{PK} = \{\text{Owner's Primary Key}, \text{Weak Entity's Partial Key (Discriminator)}\}$$

**Example:**
* Weak Entity `Dependent` (Partial Key: `Dependent_Name`, `Age`) owned by Strong Entity `Employee` (`Emp_ID` [PK]).
* **Resulting Table:**
  ```text
  Dependent (Emp_ID [FK, PK], Dependent_Name [PK], Age)
  ```

---

## Step 3: Mapping Derived Attributes

* **Rule:** Derived attributes (like `Age`, which can be calculated from `Date_of_Birth`) are generally **not mapped** as columns in the relational table.
* **Why?** Storing derived data causes redundancy and inconsistency (e.g., forgetting to update `Age` every year). Instead, calculate them dynamically using SQL queries or views.

---

## Step 4: Mapping Multi-Valued Attributes

Because relational tables must follow the **First Normal Form (1NF)** (atomic values only—no lists or arrays inside a single cell), you cannot store multi-valued attributes directly in the entity's table.

* **Rule:** Create a **new separate table** for each multi-valued attribute.
* Include the **Primary Key** of the entity as a **Foreign Key (FK)** and the multi-valued attribute itself.
* The **Primary Key** of this new table is the combination of **both** columns: `{Entity_PK, Multi_Valued_Attribute}`.

**Example:**
* `Student` has a multi-valued attribute `Phone_Number`.
* **Resulting Tables:**
  ```text
  Student (Student_ID [PK], First_Name, Last_Name)
  Student_Phone (Student_ID [FK, PK], Phone_Number [PK])
  ```

---

## Step 5: Mapping Binary Relationships (By Cardinality)

### A. One-to-One ($1:1$)
You have two main options:
1. **Foreign Key Approach (Preferred):** Add the Primary Key of one entity as a **Foreign Key** (with a `UNIQUE` constraint) in the other entity's table.
   * *Tip:* If one entity has **Total Participation** and the other has **Partial Participation**, place the Foreign Key inside the table with **Total Participation** to avoid `NULL` values.
2. **Merge Approach:** If **both** entities have Total Participation, merge them into a single table containing attributes from both.

* **Example:** `Person` ($1$) `has` ($1$) `Passport` (Total participation on `Passport`).
  ```text
  Person (Person_ID [PK], Name)
  Passport (Passport_No [PK], Expiry_Date, Person_ID [FK, UNIQUE])
  ```

### B. One-to-Many ($1:N$) or Many-to-One ($M:1$)
* **Rule:** Always place the Primary Key of the **"1" side** as a **Foreign Key** in the table on the **"Many ($N$)" side**.
* Include any descriptive attributes of the relationship in the **"Many ($N$)" side** table as well.

* **Example:** `Department` ($1$) `employs` ($N$) `Employee`.
  ```text
  Department (Dept_ID [PK], Dept_Name)
  Employee (Emp_ID [PK], Emp_Name, Salary, Dept_ID [FK])
  ```

### C. Many-to-Many ($M:N$)
You cannot place a foreign key in either table without violating 1NF or creating massive redundancy.
* **Rule:** Create a **new Junction (Bridge / Associative) Table**.
* Include the **Primary Keys of both participating entities** as **Foreign Keys (FKs)**.
* Together, these two foreign keys form the **Composite Primary Key** of the new table.
* Include any descriptive attributes of the relationship (e.g., `Enrollment_Date`, `Grade`) in this junction table.

* **Example:** `Student` ($M$) `enrolls in` ($N$) `Course` (with relationship attribute `Enrollment_Date`).
  ```text
  Student (Student_ID [PK], Name)
  Course (Course_ID [PK], Title)
  Enrolls (Student_ID [FK, PK], Course_ID [FK, PK], Enrollment_Date)
  ```

---

## Step 6: Mapping Unary (Recursive) Relationships

When an entity is related to itself (e.g., an `Employee` **manages** another `Employee`):
* **For $1:1$ or $1:N$:** Add a **self-referencing Foreign Key** in the same table that references its own Primary Key.
  ```text
  Employee (Emp_ID [PK], Name, Manager_ID [FK referencing Employee.Emp_ID])
  ```
* **For $M:N$:** Create a separate junction table containing two foreign keys, both referencing the original table's Primary Key.

---

## Step 7: Mapping Generalization / Specialization (EER)

There are three common strategies to map an `IS-A` hierarchy (e.g., `Employee` specialized into `Developer` and `Manager`):

1. **Multiple Tables (Superclass + Subclass Tables) — *Most Common*:**
   * Create a table for the superclass (`Employee`) with shared attributes.
   * Create a separate table for each subclass (`Developer`, `Manager`) containing only its unique attributes plus the superclass's PK as both PK and FK.
   ```text
   Employee (Emp_ID [PK], Name, Salary)
   Developer (Emp_ID [PK, FK], Programming_Language)
   Manager (Emp_ID [PK, FK], Team_Size)
   ```
2. **Subclass Tables Only (Good for *Total & Disjoint* constraints):**
   * No table for the superclass. Each subclass table duplicates the shared attributes along with its own.
3. **Single Table Approach (Good for few unique attributes):**
   * Put everything in one table with a `Role_Type` column. Attributes that don't apply to a row are left `NULL`.

---

## Step 8: Mapping Ternary / N-ary Relationships & Aggregation

* **Ternary / N-ary Relationship (Degree $\ge 3$):**
  * Create a **new relation (table)** representing the relationship.
  * Include the **Primary Keys of all participating entities** as **Foreign Keys (FKs)**, plus any descriptive attributes of the relationship.
  * The **Primary Key** is normally the combination of all participating FKs (unless a cardinality constraint of `1` on one side allows a smaller minimal key).
  * **Example:** `Supplier` supplies `Part` to `Project` with `Quantity`:
    ```text
    Supplies (Supplier_ID [FK, PK], Part_ID [FK, PK], Project_ID [FK, PK], Quantity)
    ```
* **Aggregation:**
  * Map the inner relationship into its own table (using its participating PKs as a composite PK), then create a table for the outer relationship referencing that inner composite PK plus the outer entity's PK.

---

## Quick-Reference Cheat Sheet

| ER Component | How to Map to Relational Tables |
| :--- | :--- |
| **Strong Entity** | Create a table; simple attributes become columns; key becomes **PK**. |
| **Composite Attribute** | Flatten into separate columns for each sub-attribute. |
| **Derived Attribute** | Do not store as a column (compute dynamically). |
| **Multi-valued Attribute** | Create a new table: `(Entity_PK [FK, PK], Attribute [PK])`. |
| **Weak Entity** | Create a table with Owner's PK as FK + Partial Key. Composite PK = `{Owner_PK, Partial_Key}`. |
| **$1:1$ Relationship** | Add FK (with `UNIQUE`) to the table with Total Participation (or merge if both are total). |
| **$1:N$ Relationship** | Add the PK of the **"1" side** as an FK to the **"Many ($N$)" side** table. |
| **$M:N$ Relationship** | Create a **new Junction Table** with both PKs as FKs (forming a Composite PK). |
| **Ternary / N-ary Relationship** | Create a **new table** containing the PKs of all participating entities as FKs + descriptive attributes. |

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[01 - Relational Model Fundamentals]] — Target relational schema terminology
- [[02 - Relational Constraints & NULLs]] — Enforcing mapped foreign keys & entity integrity
- [[01 - SQL Basics, DDL, Constraints & DML]] — Implementing mapped tables in SQL DDL
- [[02 - Anomalies & Core Normalization]] — Refining mapped tables through 1NF–BCNF
<!-- DBMS-LINKS-END -->
