
# Types of Databases

A **database model** defines the logical structure of a database—how data is stored, connected, and accessed.

---

## 1. Relational Database (RDBMS)

Organizes data into **tables (relations)** consisting of **rows (tuples)** and **columns (attributes)**.

- **Relationships:** Established using **Primary Keys (PK)** and **Foreign Keys (FK)**.
- **Query Language:** SQL (Structured Query Language).
- **Guarantees:** Strong ACID compliance (Atomicity, Consistency, Isolation, Durability).

> [!tip] Best For
> Structured data with complex relationships and strict consistency requirements.

- **Pros:** High data integrity, standardized querying (SQL), reduces redundancy via Normalization.
- **Cons:** Rigid schema; harder to scale horizontally (scaling up is easier than scaling out).
- **Examples:** MySQL, PostgreSQL, Oracle, SQL Server.
- **Use Cases:** Banking systems, e-commerce transactions, ERP/CRM systems, student records.

---

## 2. NoSQL Database ("Not Only SQL")

Designed for unstructured, semi-structured, or rapidly changing data that doesn't fit neatly into rigid tables.

- **Schema:** Flexible / schema-less.
- **Scaling:** Built for **horizontal scaling** (sharding across distributed servers).
- **Consistency Model:** Often follows **BASE** (Basically Available, Soft state, Eventual consistency) instead of strict ACID.

### Main Sub-types

| Sub-type | Structure | Best Use Case | Examples |
| :--- | :--- | :--- | :--- |
| **Document** | JSON / BSON documents | Catalogs, user profiles, CMS | MongoDB, CouchDB |
| **Key-Value** | Simple `key -> value` pairs | Caching, sessions, leaderboards | Redis, DynamoDB |
| **Column-Family** | Data stored in column families | Time-series, heavy write analytics | Apache Cassandra, HBase |
| **Graph** | Nodes (entities) & edges (links) | Social networks, fraud detection | Neo4j, Amazon Neptune |

- **Pros:** High performance at massive scale, flexible schema, great for distributed systems.
- **Cons:** Limited support for complex joins; weaker consistency guarantees in some configurations.

---

## 3. Hierarchical Database

Organizes data in a **tree-like structure** with a single root.

- **Relationships:** Strictly **one-to-many (1:N)** — each parent can have multiple children, but each child has **only one parent**.
- **Access:** Traversed top-down from the root node using pointers.

- **Pros:** Very fast for simple, predictable 1:N queries; easy to understand structure.
- **Cons:** Rigid; cannot easily represent **many-to-many (M:N)** relationships; leads to data redundancy; deleting a parent can orphan/delete child records.
- **Examples:** IBM IMS (Information Management System), Windows Registry, XML/JSON file structures.
- **Use Cases:** File systems, organizational charts, telecommunications billing.

---

## 4. Network Database

An extension of the hierarchical model that organizes data as a **directed graph (which may contain cycles)** rather than a strict tree.

- **Relationships:** Supports **many-to-many (M:N)** relationships — a child (member) can have **multiple parents (owners)**.
- **Structure:** Records are connected via linked lists/pointers called *sets* (Owner → Member).

- **Pros:** More flexible than hierarchical; avoids data redundancy; fast pointer-based navigation.
- **Cons:** Complex design and maintenance; requires navigating pointers procedurally (changes in structure break application queries).
- **Examples:** Integrated Data Store (IDS), IDMS, TurboIMAGE.
- **Use Cases:** Airline reservation systems, complex supply chains (legacy systems).

---

## 5. Object-Oriented Database (OODBMS)

Stores data directly as **objects** (just like in Object-Oriented Programming), combining data (attributes) and behavior (methods).

- **Core Concepts:** Classes, inheritance, encapsulation, polymorphism, and unique Object IDs (OIDs).
- **Impedance Mismatch:** Eliminates the need to convert OOP objects into flat relational tables (no ORM overhead).

- **Pros:** Seamless integration with OOP languages (Java, C++, Python); handles complex data types natively (CAD, multimedia, spatial data).
- **Cons:** Less standardized than SQL; steeper learning curve; slower adoption compared to RDBMS/NoSQL.
- **Examples:** db4o, ObjectDB, Versant.
- **Use Cases:** CAD/CAM engineering systems, multimedia repositories, scientific simulations.

---

## Quick Comparison

| Model | Data Structure | Relationship | Schema | Consistency | Scaling |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Relational** | Tables (rows/cols) | 1:1, 1:N, M:N | Rigid | Strong (ACID) | Vertical (primarily) |
| **NoSQL** | Docs, KV, Col, Graph | Varies (often embedded) | Flexible | Eventual (BASE) / Tunable | Horizontal |
| **Hierarchical** | Tree | 1:N only | Rigid | Strong | Vertical |
| **Network** | Graph / Linked Sets | 1:N, M:N | Rigid | Strong | Vertical |
| **Object-Oriented** | Objects & Classes | Inheritance / References | Class-based | Strong | Vertical / Hybrid |

---

## Key Takeaways
- Need **transactions & complex joins**? → **Relational**
- Need **massive scale, speed, or flexible data**? → **NoSQL**
- Strict **parent → child tree**? → **Hierarchical**
- Legacy **M:N pointer graph**? → **Network**
- Complex **multimedia/engineering objects** tied to OOP? → **Object-Oriented**

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[01 - Data Models]] — Conceptual, logical, and physical modeling levels
- [[01 - Relational Model Fundamentals]] — Deep dive into the relational model
- [[01 - NoSQL Foundations & Core Data Models]] — Deep dive into Key-Value, Document, Wide-Column & Graph
- [[04 - SQL vs. NoSQL & Database Selection]] — Choosing between relational and non-relational systems
<!-- DBMS-LINKS-END -->
