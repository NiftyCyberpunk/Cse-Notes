# 1. Data Models

A **data model** is a conceptual framework that defines how data is logically structured, stored, connected, and manipulated inside a database management system (DBMS). Because real-world data needs to be organized in a way both humans and machines can reason about, data models sit across three standard levels of abstraction:

* **Conceptual (High-Level):** Focuses on *what* the system contains (entities, attributes, relationships) for business stakeholders—most commonly drawn as an ER diagram.
* **Logical (Representational):** Translates the concept into database structures (tables, columns, keys, or documents) without tying it to a specific disk layout.
* **Physical (Low-Level):** Details *how* data actually sits on storage—indexes, partitions, file formats, and access paths.

---

## The 5 Core Database Models

| Model | Logical Structure | Relationship Handling | Schema Flexibility | Best Suited For | Examples |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Relational** | Tables (rows & columns) | Primary & Foreign Keys (joins) | Rigid, predefined | Transactional apps requiring strict consistency and ACID | MySQL, PostgreSQL |
| **NoSQL** | Document, Key-Value, Column-Family, or Graph | Embedded docs, references, or graph edges | Flexible / schema-less | High-scale, unstructured, or rapidly changing web workloads | MongoDB, Redis, Neo4j, Cassandra |
| **Hierarchical** | Inverted tree | Strict **1:N** (one parent, many children) | Rigid | Predictable, tree-structured directories and legacy mainframes | IBM IMS, Windows Registry |
| **Network** | Directed graph | **M:N** (records linked via pointers) | Rigid | Complex interdependent relationships with fixed traversal paths | IDMS, RDM |
| **Object-Oriented** | Objects & classes | Inheritance, encapsulation, object references | Class-based | Systems tightly coupled to OOP codebases to minimize impedance mismatch | db4o, ObjectDB |

---

## How Each Model Works in Practice

1. **Relational Model:** Stores data in normalized two-dimensional tables and queries it with SQL. It excels at data integrity and complex joins, though it typically scales vertically (bigger hardware) unless sharded.
2. **NoSQL Models:** Built primarily for horizontal scaling across distributed servers. They split into four common families:
   * **Document** (e.g., MongoDB): Stores JSON-like nested documents.
   * **Key-Value** (e.g., Redis): Ultra-fast dictionary lookups for caching and sessions.
   * **Column-Family** (e.g., Cassandra): Groups columns together for massive write throughput and time-series data.
   * **Graph** (e.g., Neo4j): Models nodes and edges directly for social networks and fraud detection.
3. **Hierarchical Model:** Fast and simple for top-down lookups (like a file system), but struggles with many-to-many relationships—duplicating data if a child belongs to two parents.
4. **Network Model:** Solved the hierarchical limitation by letting any record have multiple owners via physical pointers, making traversal fast but queries brittle and hard to maintain.
5. **Object-Oriented Model:** Persists objects directly as they exist in languages like Java or C++, avoiding the overhead of flattening nested objects into rows.

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[02 - Types of Databases]] — Comparison of Relational, NoSQL, Hierarchical, Network & OODBMS
- [[03 - Database System Structure and Architecture]] — Three-schema architecture & data independence
- [[01 - Relational Model Fundamentals]] — Logical relational model fundamentals
- [[01 - NoSQL Foundations & Core Data Models]] — Modern non-relational data models
<!-- DBMS-LINKS-END -->
