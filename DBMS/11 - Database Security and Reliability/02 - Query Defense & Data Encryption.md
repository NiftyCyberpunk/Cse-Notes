# Query Defense & Data Encryption

> [!abstract] Chapter Goal
> Defend your database across three critical attack surfaces beyond access control ([[01 - Access Control & Auditing]]): stopping **SQL Injection** at the application boundary using **Parameterized Queries**, securing network traffic with **Encryption in Transit (TLS)**, and protecting stolen disks/backups with **Encryption at Rest (TDE & Column-Level Encryption)**.

> [!info] E-Commerce Security Scenario (Stage 2)
> Our roles (`app_service`, `analytics_ro`, `dba_admin`) are locked down, and audit logs are streaming.
> **New Threats:**
> 1. A security tester discovers that our product search / order lookup endpoint concatenates raw user input directly into SQL—letting an attacker dump the entire `customers` table!
> 2. Traffic between our API servers and the database travels in plain text over the internal network, and raw `.ibd` data files + backups on disk are unencrypted.

---

## 1. SQL Injection (SQLi)

**SQL Injection** occurs when untrusted user input is **concatenated directly into a SQL string**, allowing an attacker to break out of the intended data literal and inject **arbitrary SQL commands** that the database executes with the application's privileges.

### Why It Happens: Mixing Code and Data
```python
# VULNERABLE CODE (NEVER DO THIS!)
order_ref = request.args.get("ref")
query = f"SELECT * FROM orders WHERE order_ref = '{order_ref}';"
cursor.execute(query)
```

If a normal user sends `ref = ORD-1042`, the query is harmless:
```sql
SELECT * FROM orders WHERE order_ref = 'ORD-1042';
```

If an attacker sends `ref = ' OR '1'='1' -- ` *(note: MySQL requires a trailing space after `--`)*, the database parses and executes:
```sql
SELECT * FROM orders WHERE order_ref = '' OR '1'='1' --';
```
Because `'1'='1'` is always `TRUE` and `--` comments out the rest of the query, the database returns **every single order in the table**!

### Common Types of SQL Injection

| Type                                | How It Works                                                                                                                             | Example Payload                                         |
| :---------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------ |
| **In-Band (Classic / Union-Based)** | Attacker uses `UNION SELECT` to append data from *other* tables directly into the HTTP response.                                         | `' UNION SELECT email, password_hash FROM customers --` |
| **Error-Based**                     | Forces the DB to throw verbose syntax/type errors that leak schema names, table names, or data.                                          | `' AND 1=CAST((SELECT version()) AS INT) --`            |
| **Blind (Boolean-Based)**           | App doesn't show DB errors or rows, so attacker asks true/false questions (`SUBSTRING(password,1,1)='a'`) and observes page differences. | `' AND (SELECT COUNT(*) FROM customers) > 1000 --`      |
| **Blind (Time-Based)**              | Forces the DB to sleep (`pg_sleep(5)` / `SLEEP(5)`) if a condition is true, inferring data bit-by-bit from response time.                | `' OR IF(1=1, SLEEP(5), 0) --`                          |

---

## 2. Parameterized Queries (Prepared Statements)

The **#1, gold-standard defense** against SQL Injection is **Parameterized Queries** (also called **Prepared Statements**).

### How They Work: Strict Separation of Code and Data
Instead of building one combined SQL string, the application sends the **SQL template (structure)** and the **user input (parameters)** to the database **separately**:

```python
# SAFE CODE (Parameterized Query)
order_ref = request.args.get("ref")
query = "SELECT * FROM orders WHERE order_ref = %s;"
cursor.execute(query, (order_ref,))
```

1. **Prepare Phase:** The database parses, validates, and compiles the query plan for `SELECT * FROM orders WHERE order_ref = $1;` **before** seeing any user input.
2. **Execute Phase:** The database binds the attacker's string (`' OR '1'='1' --`) strictly as a **literal string value**—never as executable SQL syntax! The DB simply looks for an order literally named `' OR '1'='1' --` and returns 0 rows.

### Defense-in-Depth Alongside Parameterized Queries
* **Use ORMs Safely:** ORMs (SQLAlchemy, Prisma, Hibernate) parameterize queries automatically—*unless* you drop down to raw string interpolation (`raw(f"...")`).
* **Allowlist Dynamic Identifiers:** Parameters **cannot** bind table names, column names, or `ORDER BY` directions. If a user chooses a sort column, validate it against a strict allowlist (`if sort_col in {"created_at", "total_amount"}`).
* **Least Privilege (from Chapter 1):** Even if a SQLi bug slips through, `app_service` still cannot `DROP TABLE` or read `pg_shadow`.

---

## 3. Encryption in Transit (Data in Flight)

**Encryption in Transit** protects data as it travels across networks—between **Browser $\leftrightarrow$ App Server** (HTTPS) and between **App Server $\leftrightarrow$ Database** (and **Primary $\leftrightarrow$ Read Replicas**).

### Why It Matters
Without encryption, any compromised router, switch, or rogue container on the network can run a packet sniffer (**Man-in-the-Middle / Eavesdropping**) and read raw SQL queries, authentication credentials, and customer PII in plain text.

### How It Works: TLS / SSL
Modern databases use **TLS 1.2 / TLS 1.3** over TCP:
1. **TLS Handshake:** Server presents its signed X.509 certificate; client and server negotiate a strong symmetric session key (e.g., AES-256-GCM) via asymmetric key exchange (ECDHE).
2. **Encrypted Channel:** All SQL queries and result sets are encrypted end-to-end.

### TLS Verification Modes (`sslmode` in PostgreSQL; MySQL uses `DISABLED` / `REQUIRED` / `VERIFY_CA` / `VERIFY_IDENTITY`)

| Mode (`sslmode`)                  | Encrypts Traffic? |  Verifies Server Cert?  |          Protects Against MITM?          |
| :-------------------------------- | :---------------: | :---------------------: | :--------------------------------------: |
| `disable`                         |        No         |           No            |                    No                    |
| `require`                         |      **Yes**      |           No            | **No** (accepts fake self-signed certs!) |
| `verify-ca`                       |      **Yes**      |     Yes (checks CA)     |                 Partial                  |
| **`verify-full`** *(Recommended)* |      **Yes**      | **Yes (CA + Hostname)** |      **Yes (Full MITM protection)**      |

* **Mutual TLS (mTLS):** Both the database server *and* the `app_service` client present certificates to prove identity to each other.

---

## 4. Encryption at Rest (Data on Disk)

**Encryption at Rest** protects stored data on **SSDs/HDDs**, **WAL/Redo logs**, **temporary sort files**, and **off-site backups**—so if a physical drive is stolen or an S3 backup bucket is accidentally exposed, the files are unreadable ciphertext.

### Three Layers of Encryption at Rest

```text
Layer 1: Application / Column-Level Encryption  ──► Encrypts specific PII columns (SSN, card) BEFORE sending to DB
Layer 2: Transparent Data Encryption (TDE)      ──► DB engine encrypts/decrypts pages on disk automatically
Layer 3: Full-Disk / Volume Encryption          ──► OS / Cloud (AWS EBS, LUKS) encrypts the entire storage volume
```

| Layer                                                                        | What It Protects Against                  |              Transparent to App?               |         Protects From Rogue DBA?         |
| :--------------------------------------------------------------------------- | :---------------------------------------- | :--------------------------------------------: | :--------------------------------------: |
| **Full-Disk / Volume Encryption** (AWS EBS, LUKS)                            | Stolen physical hard drives               |                    **Yes**                     |      No (OS decrypts when mounted)       |
| **Transparent Data Encryption (TDE)** (SQL Server, Oracle, MySQL Enterprise) | Stolen `.ibd` data files or raw backups   |                    **Yes**                     | No (DB decrypts for authorized `SELECT`) |
| **Column / Application-Level Encryption**                                    | **Stolen files + Rogue DBA + SQLi dumps** | No (app manages keys; limits indexing/sorting) |   **Yes!** (DB only stores ciphertext)   |

### Key Management: Envelope Encryption
**Never store encryption keys on the same disk as the encrypted data!** Modern databases use **Envelope Encryption** with an external **KMS** (AWS KMS, HashiCorp Vault, GCP KMS):
1. **DEK (Data Encryption Key):** A fast symmetric key (e.g., **AES-256**) that encrypts the actual database pages/columns.
2. **KEK (Key Encryption Key / Master Key):** Stored safely inside a Hardware Security Module (**HSM / KMS**) and **never leaves the KMS**. The KEK encrypts the DEK.
3. **Key Rotation:** You can rotate the KEK in KMS without having to re-encrypt terabytes of database pages!

---

## Quick-Reference Cheat Sheet

| Concept                   | Core Takeaway                                                                                                              |
| :------------------------ | :------------------------------------------------------------------------------------------------------------------------- |
| **SQL Injection**         | Concatenating raw user input into SQL lets attackers execute arbitrary commands.                                           |
| **Parameterized Queries** | Separates SQL **structure** from **data**; primary, foolproof defense against SQLi.                                        |
| **Encryption in Transit** | Uses **TLS 1.3** (`sslmode=verify-full`) to stop eavesdropping & MITM on the network.                                      |
| **Encryption at Rest**    | Protects disks/backups via **Volume Encryption**, **TDE**, or **Column-Level Encryption** (protects even from rogue DBAs). |
| **Envelope Encryption**   | **DEK** encrypts data; **KEK** (in KMS/HSM) encrypts the DEK—never store keys with data.                                   |

---

**Previous Chapter:** [[01 - Access Control & Auditing]]
**Next Chapter:** [[03 - Backups & Point-in-Time Recovery]] *(Full vs. Incremental Backups, Logical vs. Physical Backups, and rewinding accidental `DROP TABLE` disasters with Point-in-Time Recovery).*

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[07 - Prepared Statements & SQL Transactions]] — SQL syntax and mechanics of Prepared Statements
- [[01 - Database Architecture & Connection Management]] — TLS handshake overhead & Connection Pooling
<!-- DBMS-LINKS-END -->
