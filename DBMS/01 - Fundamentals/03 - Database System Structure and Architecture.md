# 1. Database Users and Database Administrators

A database system is used by different categories of people. Each category interacts with the database according to its responsibilities and requirements.

## 1.1 Types of Database Users

### 1. Database Administrator (DBA)

A Database Administrator is responsible for the overall management, maintenance, security and performance of a database system.

**Responsibilities:**

- Database installation and configuration.
    
- Managing user accounts and permissions.
    
- Database security and authorization.
    
- Backup and recovery.
    
- Performance monitoring and optimization.
    
- Storage management.
    
- Managing concurrency and availability.
    
- Database maintenance and upgrades.
    

**Example:** A DBA in a banking system ensures that customer data is secure, database backups are maintained and database performance remains reliable.

### 2. Database Designers

Database designers are responsible for designing the structure of a database according to the requirements of an organization.

**Responsibilities:**

- Identifying entities and attributes.
    
- Defining relationships between entities.
    
- Designing database schemas.
    
- Defining constraints.
    
- Determining keys.
    
- Ensuring an efficient database structure.
    

**Example:** Designing tables for Students, Courses, Teachers and Enrollments in a college database.

### 3. Application Programmers / Developers

Application programmers develop software applications that interact with databases.

**Responsibilities:**

- Writing application code.
    
- Executing SQL queries through applications.
    
- Implementing database operations.
    
- Handling database connections.
    
- Implementing business logic.
    
- Managing application-level transactions.
    

**Example:** A backend developer using Spring Boot, Hibernate and MySQL to build a student management application.

### 4. End Users

End users interact with the database to retrieve or modify information.

They can be classified into the following categories:

**A. Naive or Parametric Users**

Users who interact with predefined applications and execute repetitive database operations without knowing the internal database structure.

Examples:

- Bank cashiers.
    
- Railway reservation clerks.
    
- Airline reservation staff.
    

**B. Casual Users**

Users who occasionally access the database and execute different queries depending on their requirements.

Examples:

- College administrators.
    
- Managers.
    
- Department heads.
    

**C. Sophisticated Users**

Users who understand database systems and interact with them using advanced queries and analysis tools.

Examples:

- Data analysts.
    
- Researchers.
    
- Engineers working with complex database queries.
    

**D. Standalone Users**

Users who maintain personal databases using ready-made database applications.

Example: A person maintaining a personal inventory database using Microsoft Access.

### 5. Specialized Users

Specialized users develop or use specialized database applications that do not fit conventional data-processing requirements.

Examples:

- Scientific database applications.
    
- Geographic Information Systems (GIS).
    
- Computer-aided design systems.
    
- Artificial intelligence applications.
    

## 1.2 Database Administrator (DBA) vs Database Designer

|Database Administrator|Database Designer|
|---|---|
|Manages the database system.|Designs the database structure.|
|Focuses on security, performance and availability.|Focuses on entities, relationships and schemas.|
|Handles backup and recovery.|Defines tables, attributes and constraints.|
|Manages users and permissions.|Identifies data requirements.|

**Important:** In smaller organizations, one person may perform both roles.

---

# 2. Database Languages

A DBMS provides different languages or language categories to define, manipulate, retrieve and control database information.

SQL (Structured Query Language) is the most widely used language for relational databases.

The major categories are:

1. DDL – Data Definition Language
    
2. DML – Data Manipulation Language
    
3. DQL – Data Query Language
    
4. DCL – Data Control Language
    
5. TCL – Transaction Control Language
    

## 2.1 DDL – Data Definition Language

DDL is used to define and modify the structure of database objects.

It deals with database schemas, tables, indexes and other structural objects.

**Common DDL Commands:**

### CREATE

Used to create database objects.

```
CREATE TABLE Students (
    student_id INT PRIMARY KEY,
    name VARCHAR(100),
    branch VARCHAR(50),
    age INT
);
```

### ALTER

Used to modify the structure of an existing database object.

```
ALTER TABLE Students
ADD email VARCHAR(100);
```

### DROP

Used to remove a database object completely.

```
DROP TABLE Students;
```

### TRUNCATE

Used to remove all rows from a table while retaining its structure.

```
TRUNCATE TABLE Students;
```

### RENAME

Used to change the name of a database object.

```
RENAME TABLE Students TO CollegeStudents;
```

**Key Points:**

- DDL deals with database structure.
    
- It defines and modifies schema objects.
    
- In MySQL, most DDL statements cause an implicit commit.
    

## 2.2 DML – Data Manipulation Language

DML is used to insert, update and delete data stored in database tables.

**Common DML Commands:**

### INSERT

Used to insert new records.

```
INSERT INTO Students
(student_id, name, branch, age)
VALUES
(101, 'Rahul', 'CSE', 20);
```

### UPDATE

Used to modify existing records.

```
UPDATE Students
SET age = 21
WHERE student_id = 101;
```

### DELETE

Used to remove records from a table.

```
DELETE FROM Students
WHERE student_id = 101;
```

**Key Points:**

- DML works with the actual records.
    
- It modifies the data stored in tables.
    
- DML operations can generally be controlled using transactions.
    

## 2.3 DQL – Data Query Language

DQL is used to retrieve information from a database.

The main DQL command is SELECT.

### SELECT

```
SELECT *
FROM Students;
```

Retrieving specific columns:

```
SELECT name, branch
FROM Students;
```

Using conditions:

```
SELECT *
FROM Students
WHERE branch = 'CSE';
```

Using sorting:

```
SELECT *
FROM Students
ORDER BY age DESC;
```

Using grouping:

```
SELECT branch, COUNT(*)
FROM Students
GROUP BY branch;
```

**Key Points:**

- DQL retrieves data.
    
- SELECT is its primary command.
    
- Retrieval does not normally modify the stored records.
    

**Note:** Some SQL classifications consider SELECT part of DML rather than a separate DQL category. DQL is commonly taught separately in academic DBMS courses.

## 2.4 DCL – Data Control Language

DCL is used to control access and permissions in a database.

Its main commands are:

### GRANT

Used to provide privileges to database users.

```
GRANT SELECT, INSERT
ON college.Students
TO 'student_user'@'localhost';
```

### REVOKE

Used to remove previously granted privileges.

```
REVOKE INSERT
ON college.Students
FROM 'student_user'@'localhost';
```

**Key Points:**

- DCL manages database access permissions.
    
- It helps implement database security.
    
- GRANT provides privileges.
    
- REVOKE removes privileges.
    

## 2.5 TCL – Transaction Control Language

TCL is used to manage transactions in a database.

A transaction is a logical unit of database operations.

**Common TCL Commands:**

### COMMIT

Permanently saves the changes made by the current transaction.

```
START TRANSACTION;

UPDATE Accounts
SET balance = balance - 1000
WHERE account_id = 101;

COMMIT;
```

### ROLLBACK

Undoes changes made by the current transaction that have not been committed.

```
START TRANSACTION;

UPDATE Accounts
SET balance = balance - 1000
WHERE account_id = 101;

ROLLBACK;
```

### SAVEPOINT

Creates a point within a transaction to which we can roll back.

```
START TRANSACTION;

UPDATE Accounts
SET balance = balance - 1000
WHERE account_id = 101;

SAVEPOINT first_update;

UPDATE Accounts
SET balance = balance + 1000
WHERE account_id = 102;

ROLLBACK TO SAVEPOINT first_update;

COMMIT;
```

### SET TRANSACTION

Used to configure transaction characteristics, such as isolation level.

```
SET TRANSACTION ISOLATION LEVEL
READ COMMITTED;
```

**Key Points:**

- TCL manages transaction execution.
    
- COMMIT saves transaction changes.
    
- ROLLBACK undoes uncommitted changes.
    
- SAVEPOINT creates an intermediate rollback point.
    

## 2.6 Comparison of Database Languages

|Language|Full Form|Purpose|Commands|
|---|---|---|---|
|DDL|Data Definition Language|Defines database structure|CREATE, ALTER, DROP, TRUNCATE|
|DML|Data Manipulation Language|Modifies stored data|INSERT, UPDATE, DELETE|
|DQL|Data Query Language|Retrieves data|SELECT|
|DCL|Data Control Language|Controls permissions|GRANT, REVOKE|
|TCL|Transaction Control Language|Manages transactions|COMMIT, ROLLBACK, SAVEPOINT|

---

# 3. Three-Schema Architecture

The Three-Schema Architecture is a database architecture that separates the database into three different levels of abstraction.

It was introduced to separate user applications from the physical representation of data and support data independence.

The three levels are:

1. External Level
    
2. Conceptual Level
    
3. Internal Level
    

## 3.1 External Level (View Level)

The external level is the highest level of database abstraction.

It describes how individual users or applications view the database.

Different users can have different external views of the same database.

**Example:**

Consider a college database.

A student may access:

- Student name.
    
- Roll number.
    
- Attendance.
    
- Examination results.
    

A college accountant may access:

- Student ID.
    
- Fee details.
    
- Payment status.
    

Both users access the same database but see different views.

**Characteristics:**

- Provides user-specific views.
    
- Hides unnecessary information.
    
- Improves security.
    
- Simplifies database interaction.
    

## 3.2 Conceptual Level (Logical Level)

The conceptual level describes the complete logical structure of the database.

It defines:

- Entities.
    
- Attributes.
    
- Relationships.
    
- Data types.
    
- Constraints.
    
- Relationships between tables.
    

It does not describe how data is physically stored.

**Example:**

A college database may have:

Students(student_id, name, branch)

Courses(course_id, course_name)

Enrollments(student_id, course_id)

The conceptual level defines these structures and their relationships.

**Characteristics:**

- Describes the overall database structure.
    
- Hides physical storage details.
    
- Defines relationships and constraints.
    
- Usually has one conceptual schema for the database.
    

## 3.3 Internal Level (Physical Level)

The internal level is the lowest level of database abstraction.

It describes how data is physically stored and organized.

It deals with:

- File organization.
    
- Storage allocation.
    
- Record formats.
    
- Index structures.
    
- Data blocks.
    
- Access paths.
    

**Example:**

A DBMS may use B+ Tree indexes to locate student records efficiently and organize table data into storage pages.

**Characteristics:**

- Describes physical data storage.
    
- Deals with storage structures and access paths.
    
- Focuses on storage efficiency and performance.
    
- Hides physical implementation details from higher levels.
    

## 3.4 Three-Schema Architecture Diagram

```
        USERS / APPLICATIONS
                 |
        +--------+--------+
        |        |        |
      View 1   View 2   View 3
        |        |        |
        +--------+--------+
                 |
         EXTERNAL LEVEL
                 |
      External-Conceptual
             Mapping
                 |
         CONCEPTUAL LEVEL
                 |
       Conceptual-Internal
             Mapping
                 |
          INTERNAL LEVEL
                 |
          PHYSICAL STORAGE
```

## 3.5 Mappings in Three-Schema Architecture

Mappings define the relationship between different schema levels.

**1. External-Conceptual Mapping**

Connects external views with the conceptual schema.

It specifies how information in a particular user view corresponds to the overall logical database structure.

**2. Conceptual-Internal Mapping**

Connects the conceptual schema with the internal schema.

It specifies how logical database structures are represented in physical storage.

## 3.6 Advantages of Three-Schema Architecture

1. Provides data abstraction.
    
2. Supports data independence.
    
3. Separates user views from physical storage.
    
4. Improves security through different external views.
    
5. Makes database maintenance easier.
    
6. Allows changes at lower levels with minimal impact on higher levels.
    

---

# 4. Data Independence

Data independence is the ability to modify the schema at one level of a database system without requiring changes at the next higher level.

It is one of the major advantages of the Three-Schema Architecture.

There are two types:

1. Physical Data Independence
    
2. Logical Data Independence
    

## 4.1 Physical Data Independence

Physical data independence is the ability to modify the internal schema without changing the conceptual schema.

In simple words, changes in physical storage should not affect the logical structure of the database.

**Examples:**

1. Changing file organization.
    
2. Adding or removing an index.
    
3. Changing storage allocation.
    
4. Moving database files to another storage device.
    
5. Changing physical record organization.
    

**Example:**

Suppose a student database initially uses a table scan to retrieve student records.

Later, the DBA creates an index on student_id to improve query performance.

The physical storage and access mechanism change, but the logical table structure remains the same.

Applications can continue using the same SQL queries.

## 4.2 Logical Data Independence

Logical data independence is the ability to modify the conceptual schema without requiring changes to external schemas or application programs.

In simple words, changes in the logical database structure should not affect existing user views.

**Examples:**

1. Adding a new attribute to an existing table.
    
2. Adding a new table.
    
3. Splitting a logical relation into multiple relations while preserving existing application views.
    
4. Modifying relationships without affecting existing external views.
    

**Example:**

Initially, the Students table contains:

Students(student_id, name, branch)

Later, a new attribute is added:

Students(student_id, name, branch, email)

If an existing application uses only student_id, name and branch, it can continue working without modification, provided its external view and interface remain compatible.

## 4.3 Physical vs Logical Data Independence

|Physical Data Independence|Logical Data Independence|
|---|---|
|Changes internal schema.|Changes conceptual schema.|
|Does not require changes to conceptual schema.|Does not require changes to external schemas or applications.|
|Deals with physical storage.|Deals with logical database structure.|
|Comparatively easier to achieve.|Comparatively harder to achieve.|
|Example: Adding an index.|Example: Adding an attribute.|

## 4.4 Why Is Logical Data Independence Harder?

Physical data independence mainly hides physical storage details from the logical structure.

Logical data independence must preserve the meaning and structure of information expected by existing user views and applications.

A change in the conceptual schema can affect:

- Existing relationships.
    
- Application queries.
    
- External views.
    
- Constraints.
    
- Business logic.
    

Therefore, maintaining logical independence is generally more difficult.

---

# 5. Database Instances and Schemas

Schema and instance are two fundamental concepts in DBMS.

They describe the structure of a database and the actual data stored in it.

## 5.1 Database Schema

A database schema is the overall logical design or structure of a database.

It defines:

- Tables.
    
- Attributes.
    
- Data types.
    
- Constraints.
    
- Relationships.
    
- Keys.
    

A schema describes how the database is organized, not the actual records stored inside it.

**Example:**

Consider the following table definition:

```
CREATE TABLE Students (
    student_id INT PRIMARY KEY,
    name VARCHAR(100),
    branch VARCHAR(50),
    age INT
);
```

This table definition represents part of the database schema.

It defines the table structure and its attributes.

**Characteristics of Schema:**

1. Represents the database structure.
    
2. Defined during database design.
    
3. Changes less frequently than data.
    
4. Also called the intension of a database.
    

## 5.2 Database Instance

A database instance is the actual data stored in the database at a particular moment in time.

It changes whenever records are inserted, updated or deleted.

**Example:**

Consider the Students table:

|student_id|name|branch|age|
|---|---|---|---|
|101|Rahul|CSE|20|
|102|Aman|ECE|21|
|103|Priya|CSE|19|

These actual records represent the database instance at that particular moment.

If another student is inserted, the instance changes, but the schema generally remains unchanged.

**Characteristics of Instance:**

1. Represents actual database contents.
    
2. Changes frequently.
    
3. Modified using database operations.
    
4. Also called the extension of a database.
    

## 5.3 Schema vs Instance

|Schema|Instance|
|---|---|
|Defines database structure.|Represents actual stored data.|
|Changes relatively infrequently.|Changes frequently.|
|Defined using schema definition commands.|Modified through data manipulation operations.|
|Also called intension.|Also called extension.|
|Example: Students(student_id, name, age).|Example: (101, Rahul, 20).|

## 5.4 Types of Database Schemas

In the context of Three-Schema Architecture, schemas are classified into:

**1. External Schema**

Defines the database view for a particular user or application.

**2. Conceptual Schema**

Defines the complete logical structure of the database.

**3. Internal Schema**

Defines the physical organization and storage of the database.

These three schemas correspond to the three levels of the Three-Schema Architecture.

## 5.5 Example: Schema and Instance

Suppose we have:

**Schema:**

```
Students(
    student_id INT,
    name VARCHAR(100),
    branch VARCHAR(50)
)
```

**Instance:**

|student_id|name|branch|
|---|---|---|
|101|Rahul|CSE|
|102|Aman|ECE|

Now execute:

```
INSERT INTO Students
VALUES (103, 'Priya', 'CSE');
```

The database instance changes because a new record is inserted.

However, the schema remains the same because no structural modification has occurred.

---

# Quick Revision

|Topic|Important Point|
|---|---|
|DBA|Manages and maintains the database system.|
|Database Designer|Designs database structure.|
|Application Programmer|Develops applications that interact with databases.|
|Naive User|Uses predefined database applications.|
|Casual User|Accesses databases occasionally.|
|Sophisticated User|Uses advanced database tools and queries.|
|DDL|Defines database structure.|
|DML|Modifies stored data.|
|DQL|Retrieves data.|
|DCL|Controls permissions.|
|TCL|Manages transactions.|
|External Level|User-specific database views.|
|Conceptual Level|Overall logical database structure.|
|Internal Level|Physical data storage.|
|Physical Data Independence|Internal changes without conceptual changes.|
|Logical Data Independence|Conceptual changes without external view changes.|
|Schema|Database structure.|
|Instance|Actual data at a particular moment.|
|Intension|Schema.|
|Extension|Instance.|

---

# Interview Questions

## Database Users

1. Who is a DBA? Explain the responsibilities of a DBA.
    
2. Differentiate between a database administrator and a database designer.
    
3. What are naive users?
    
4. Differentiate between casual and sophisticated users.
    
5. What is the role of an application programmer?
    

## Database Languages

6. What is DDL? Give examples.
    
7. Differentiate between DDL and DML.
    
8. What is the difference between DELETE, DROP and TRUNCATE?
    
9. What is DQL?
    
10. Differentiate between GRANT and REVOKE.
    
11. What is the purpose of COMMIT and ROLLBACK?
    
12. What is a SAVEPOINT?
    
13. Is SELECT considered DML or DQL?
    

## Three-Schema Architecture

14. Explain the Three-Schema Architecture.
    
15. What is the external level?
    
16. What is the conceptual level?
    
17. What is the internal level?
    
18. What are external-conceptual and conceptual-internal mappings?
    
19. How does Three-Schema Architecture support data independence?
    

## Data Independence

20. Define data independence.
    
21. Differentiate between physical and logical data independence.
    
22. Why is logical data independence harder to achieve?
    
23. Give practical examples of both types.
    

## Schema and Instance

24. What is a database schema?
    
25. What is a database instance?
    
26. Differentiate between schema and instance.
    
27. What are intension and extension?
    
28. Can a database instance change without changing its schema?
    
29. What are the different types of schemas in Three-Schema Architecture?
    

---

# Revision Checklist

- Understand all categories of database users.
    
- Understand the responsibilities of a DBA.
    
- Learn DDL commands with SQL examples.
    
- Learn DML commands with SQL examples.
    
- Understand DQL and SELECT.
    
- Understand DCL and database permissions.
    
- Practice TCL commands.
    
- Understand the Three-Schema Architecture diagram.
    
- Understand all three abstraction levels.
    
- Understand external-conceptual mapping.
    
- Understand conceptual-internal mapping.
    
- Differentiate physical and logical data independence.
    
- Understand database schema and instance.
    
- Learn intension and extension.
    
- Solve the interview questions independently.

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[01 - SQL Basics, DDL, Constraints & DML]] — Practical DDL and DML syntax
- [[06 - Views & Procedural SQL Objects]] — External views and logical data independence in SQL
- [[01 - Access Control & Auditing]] — DCL (GRANT/REVOKE), roles & DBA security
- [[01 - On-Disk Storage & Page Layout]] — Internal/physical level storage layout
- [[01 - Database Architecture & Connection Management]] — Client-server, 2-tier/3-tier deployment & pooling
<!-- DBMS-LINKS-END -->
