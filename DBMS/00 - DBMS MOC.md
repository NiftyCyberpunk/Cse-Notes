---
tags:
  - dbms
  - moc
  - cs-fundamentals
---
# DBMS — Master Map of Content (MOC)

> [!abstract] Vault Overview
> Complete 12-unit Database Management Systems knowledge base (55 chapters) spanning relational theory, SQL, normalization, indexing, query optimization, transactions, storage internals, distributed scaling, security/reliability, and modern NoSQL architectures.

---

## Core Curriculum (Units 01–12)

### 01 — Fundamentals
1. [[01 - Introduction to DBMS]]
2. [[02 - Types of Databases]]
3. [[03 - Database System Structure and Architecture]]

### 02 — ER Model
1. [[01 - Data Models]]
2. [[02 - Entities and Attributes]]
3. [[03 - Relationships & Constraints in the ER Model]]
4. [[04 - Keys in DBMS]]
5. [[05 - ER Diagrams]]
6. [[06 - Strong Entities and Weak Entities]]
7. [[07 - Extended ER (EER) Model]]
8. [[08 - Mapping ER Diagrams to Relational Tables]]

### 03 — Relational Model
1. [[01 - Relational Model Fundamentals]]
2. [[02 - Relational Constraints & NULLs]]
3. [[03 - Relational Algebra]]
4. [[04 - Relational Calculus]]

### 04 — SQL
1. [[01 - SQL Basics, DDL, Constraints & DML]]
2. [[02 - Querying, Filtering & Aggregation]]
3. [[03 - Joins & Set Operations]]
4. [[04 - Subqueries & Predicate Operators]]
5. [[05 - CTEs & Window Functions]]
6. [[06 - Views & Procedural SQL Objects]]
7. [[07 - Prepared Statements & SQL Transactions]]

### 05 — Functional Dependencies & Normalization
1. [[01 - Functional Dependencies & Keys]]
2. [[02 - Anomalies & Core Normalization]]
3. [[03 - Decomposition Properties]]
4. [[04 - Higher Normal Forms & Denormalization]]

### 06 — Indexing & Data Structures
1. [[01 - Index Fundamentals & Classification]]
2. [[02 - Index Data Structures]]
3. [[03 - Practical Index Design]]
4. [[04 - Execution Plans & Performance Trade-offs]]

### 07 — Query Processing & Optimization
1. [[01 - Query Processing Architecture & Query Plans]]
2. [[02 - Logical Optimization & Query Rewriting]]
3. [[03 - Cost Based Optimization & Statistics]]
4. [[04 - Physical Execution, Join Algorithms & Performance Tuning]]

### 08 — Transactions & Concurrency Control
1. [[01 - Transaction Fundamentals & Schedules]]
2. [[02 - Serializability & Recoverability]]
3. [[03 - Concurrency Problems & Isolation Levels]]
4. [[04 - Lock-Based Concurrency Control & Deadlocks]]
5. [[05 - Timestamp Ordering, Optimistic Control & MVCC]]

### 09 — Database Storage Internals
1. [[01 - On-Disk Storage & Page Layout]]
2. [[02 - Buffer Management & Memory Caching]]
3. [[03 - Logging & Crash Recovery]]
4. [[04 - InnoDB Storage Engine Internals]]

### 10 — Database Architecture & Scaling
1. [[01 - Database Architecture & Connection Management]]
2. [[02 - Database Replication]]
3. [[03 - Partitioning & Sharding]]
4. [[04 - Distributed Consistency, Transactions & Systems]]

### 11 — Database Security & Reliability
1. [[01 - Access Control & Auditing]]
2. [[02 - Query Defense & Data Encryption]]
3. [[03 - Backups & Point-in-Time Recovery]]
4. [[04 - High Availability, Failover & Disaster Recovery]]

### 12 — NoSQL & Modern Database Systems
1. [[01 - NoSQL Foundations & Core Data Models]]
2. [[02 - Document & Search Engine Internals]]
3. [[03 - Redis Internals & Distributed Architecture]]
4. [[04 - SQL vs. NoSQL & Database Selection]]

---

## Cross-Unit Study Trails (For Revision & Interviews)

* **Life of a `SELECT` Query:** [[02 - Querying, Filtering & Aggregation]] → [[03 - Relational Algebra]] → [[01 - Query Processing Architecture & Query Plans]] → [[02 - Logical Optimization & Query Rewriting]] → [[03 - Cost Based Optimization & Statistics]] → [[04 - Physical Execution, Join Algorithms & Performance Tuning]] → [[04 - Execution Plans & Performance Trade-offs]]
* **Life of an `UPDATE` & Crash Recovery:** [[01 - Transaction Fundamentals & Schedules]] → [[01 - On-Disk Storage & Page Layout]] → [[02 - Buffer Management & Memory Caching]] → [[03 - Logging & Crash Recovery]] → [[04 - InnoDB Storage Engine Internals]] → [[03 - Backups & Point-in-Time Recovery]]
* **Concurrency & Isolation Stack:** [[07 - Prepared Statements & SQL Transactions]] → [[02 - Serializability & Recoverability]] → [[03 - Concurrency Problems & Isolation Levels]] → [[04 - Lock-Based Concurrency Control & Deadlocks]] → [[05 - Timestamp Ordering, Optimistic Control & MVCC]] → [[04 - InnoDB Storage Engine Internals]]
* **Scaling an E-Commerce Backend:** [[01 - Database Architecture & Connection Management]] → [[02 - Database Replication]] → [[03 - Partitioning & Sharding]] → [[04 - Distributed Consistency, Transactions & Systems]] → [[04 - High Availability, Failover & Disaster Recovery]] → [[04 - SQL vs. NoSQL & Database Selection]]
* **Data Modeling & Schema Design:** [[05 - ER Diagrams]] → [[08 - Mapping ER Diagrams to Relational Tables]] → [[01 - Functional Dependencies & Keys]] → [[02 - Anomalies & Core Normalization]] → [[03 - Decomposition Properties]] → [[04 - Higher Normal Forms & Denormalization]] → [[01 - NoSQL Foundations & Core Data Models]]
