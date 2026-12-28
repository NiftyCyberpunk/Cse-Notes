# Access Control & Auditing

> [!abstract] Chapter Goal
> Master the **AAA Security Model** (**Authentication**, **Authorization**, and **Auditing/Accounting**) inside a DBMS—verifying who is connecting, enforcing least-privilege access via **Roles and Privileges**, and maintaining a tamper-evident **Audit Trail** of sensitive database activity.

> [!info] E-Commerce Security Scenario (Chapters 1–4)
> Our scaled e-commerce database holds sensitive tables: `customers` (PII), `orders`, and `payments`. Right now, every developer, BI dashboard, and backend server connects using the **same `root` / `postgres` superuser account**—a ticking security time bomb!
> In this chapter, we lock it down into three distinct personas:
> 1. **`app_service`** (Backend API — needs read/write on `orders` and `customers`, never `DROP TABLE`).
> 2. **`analytics_ro`** (BI / Data Team — needs read-only access on `orders`, zero access to `payments`).
> 3. **`dba_admin`** (Database Admin — schema migrations and maintenance, strictly audited).

---

## 1. The AAA Security Pipeline

Every time a client or backend service connects to a database, it passes through three distinct security gates:

```text
Incoming Connection
        │
        ▼
1. Authentication (AuthN) ──► "Who are you?" (Verify identity via password, cert, or IAM token)
        │
        ▼
2. Authorization (AuthZ)  ──► "What can you do?" (Check Roles, Privileges, and Row-Level policies)
        │
        ▼
3. Auditing (Accounting)  ──► "What did you do?" (Log sensitive queries, logins, and DDL to SIEM)
```

---

## 2. Database Authentication (AuthN)

**Database Authentication** is the process of **verifying the identity** of a user or application before granting a database session.

### Common Authentication Methods

| Method | How It Works | Security Level & Best Use |
| :--- | :--- | :--- |
| **Password-Based (Hashed)** | Client proves knowledge of a password using a challenge-response hash (**`SCRAM-SHA-256`** in PostgreSQL, **`caching_sha2_password`** in MySQL 8+). | **Standard.** Never use legacy plain-text or `MD5` auth; always pair with TLS. |
| **Certificate-Based (mTLS)** | Both server and client present signed X.509 SSL/TLS certificates to verify identity. | **Very High.** Ideal for service-to-service connections (`app_service` $\rightarrow$ DB). |
| **Federated / External (LDAP, Kerberos, SSO)** | Database delegates identity verification to a central corporate directory (e.g., Active Directory, Okta). | **High.** Centralized employee onboarding/offboarding—disable one account and DB access vanishes instantly. |
| **Cloud IAM / Short-Lived Tokens** | Services request temporary, cryptographically signed tokens (e.g., AWS RDS IAM Auth, GCP Cloud SQL IAM) valid for ~15 minutes. | **Best Practice in Cloud.** Eliminates static hardcoded passwords in config files! |

> [!warning] Network-Level Defense First
> Never expose port `5432` or `3306` to the public internet! Always combine authentication with **IP allowlisting / private VPC subnets** (e.g., `pg_hba.conf` in PostgreSQL) so attackers cannot even attempt brute-force logins.

---

## 3. Authorization (AuthZ)

Once a user is authenticated, **Authorization** determines **which database objects they can access and which operations they can perform**.

### The Golden Rule: Principle of Least Privilege (PoLP)
Every user and application account should be granted **only the minimum permissions strictly required** to do its job—and nothing more.
* If `app_service` gets compromised via a bug, an attacker still **cannot** `DROP TABLE orders` or read `pg_shadow`!

### Access Control Models in DBMS
1. **DAC (Discretionary Access Control):** Object owners grant/revoke permissions directly to users (`GRANT` / `REVOKE`).
2. **RBAC (Role-Based Access Control) *(Industry Standard)*:** Permissions are assigned to **Roles** (job functions like `analytics_ro`), and users are assigned to those roles.
3. **Fine-Grained Access Control:**
   * **Column-Level Security:** Grant `SELECT (order_id, total_amount)` on `orders` while hiding `credit_card_last4`.
   * **Row-Level Security (RLS):** Attach a `WHERE` policy directly to a table so a multi-tenant user can *only* ever see rows where `tenant_id = current_user_tenant()`.

---

## 4. Roles and Privileges

Managing permissions user-by-user breaks down quickly when a company has 50 engineers and 10 microservices. **Roles** solve this by acting as reusable **named bundles of privileges**.

### Types of Privileges
* **System / Global Privileges:** Database-wide powers (`CREATE DATABASE`, `CREATE ROLE`, `SUPERUSER`, `REPLICATION`).
* **Object Privileges:** Permissions on specific tables, views, or schemas (`SELECT`, `INSERT`, `UPDATE`, `DELETE`, `REFERENCES`, `EXECUTE`).

> [!example] Locking Down Our E-Commerce Database (PostgreSQL RBAC Syntax — MySQL uses separate single-table `GRANT`s)
> ```sql
> -- 1. Create functional Roles (no login by themselves)
> CREATE ROLE app_service_role;
> CREATE ROLE analytics_ro_role;
>
> -- 2. Grant least-privilege permissions to each Role
> GRANT SELECT, INSERT, UPDATE ON orders, customers TO app_service_role;
> GRANT SELECT ON orders TO analytics_ro_role;
> -- Notice: analytics_ro_role gets ZERO access to payments or customers PII!
>
> -- 3. Create actual Login Users and assign them to Roles
> CREATE USER checkout_api WITH PASSWORD 'strong_vault_secret';
> GRANT app_service_role TO checkout_api;
>
> CREATE USER bi_dashboard WITH PASSWORD 'another_strong_secret';
> GRANT analytics_ro_role TO bi_dashboard;
>
> -- 4. Revoking access later (instant offboarding)
> REVOKE analytics_ro_role FROM bi_dashboard;
> ```

> [!danger] Watch Out for `WITH GRANT OPTION`
> If you run `GRANT SELECT ON orders TO alice WITH GRANT OPTION;`, Alice can pass that privilege on to Bob. Later, revoking Alice's access can trigger confusing **cascading revokes** (`REVOKE ... CASCADE`) or leave orphaned permissions. Avoid `WITH GRANT OPTION` in production—manage all grants centrally through DBA-controlled roles!

---

## 5. Database Auditing

Authentication and Authorization are **preventive controls**; **Database Auditing** is a **detective control** that records *who* accessed or modified *what* data, and *when*.

### Why Auditing Is Mandatory
1. **Forensics & Breach Investigation:** If customer PII leaks, audit logs reveal which account ran `SELECT * FROM customers` at 3:00 AM.
2. **Compliance:** Required by **PCI-DSS** (payments), **HIPAA** (healthcare), **GDPR**, and **SOC 2**.
3. **Insider Threat Detection:** Even a `dba_admin` with full privileges knows their actions are being logged.

### What Should You Audit? (And What Shouldn't You?)
Logging *every single `SELECT`* on a 20,000-QPS `orders` table will **destroy disk I/O and fill up storage in hours**. Instead, audit selectively:
* **Always Audit:**
  * Failed login attempts (detects brute-force attacks).
  * Privilege changes (`GRANT`, `REVOKE`, `CREATE USER`).
  * Schema changes / DDL (`ALTER TABLE`, `DROP TABLE`).
  * Access to high-sensitivity tables (`payments`, `users_pii`).
  * All queries executed by `dba_admin` / superusers.

### Tools & Tamper-Evidence
* **Tools:** **`pgAudit`** (PostgreSQL extension), **MySQL Enterprise Audit** / MariaDB Audit Plugin, **SQL Server Audit**, or cloud-native trails (AWS CloudTrail / RDS Audit Logs).
* **Golden Rule of Audit Logs — Ship Off-Box:** Stream audit logs in real time to an **append-only external SIEM** (e.g., Splunk, Datadog, AWS S3 with Object Lock). If an attacker compromises `dba_admin`, they must **not** be able to delete or edit the audit logs on the database server!

---

## Quick-Reference Cheat Sheet

| Concept | Core Takeaway |
| :--- | :--- |
| **Authentication (AuthN)** | Verifies **who** is connecting (`SCRAM-SHA-256`, mTLS, LDAP/Kerberos, short-lived IAM tokens). |
| **Authorization (AuthZ)** | Verifies **what** they can do; always enforce **Principle of Least Privilege (PoLP)**. |
| **Roles & Privileges (RBAC)** | Bundle `SELECT`/`INSERT`/`UPDATE` grants into Roles (`app_service`, `analytics_ro`) and assign users to Roles. |
| **Row-Level Security (RLS)** | Filters rows automatically per user/tenant at the database engine level. |
| **Database Auditing** | Logs failed logins, DDL, privilege changes, and sensitive reads; ship off-box to a **tamper-evident SIEM**. |

---

**Next Chapter:** [[02 - Query Defense & Data Encryption]] *(defending against SQL Injection with Parameterized Queries, plus Encryption in Transit and Encryption at Rest).*

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[01 - Introduction to DBMS]] — Database security as a core DBMS advantage
- [[03 - Database System Structure and Architecture]] — DBA responsibilities and DCL (GRANT/REVOKE)
- [[06 - Views & Procedural SQL Objects]] — Using views and triggers for security and auditing
- [[01 - Database Architecture & Connection Management]] — Isolating databases in private 3-tier networks
<!-- DBMS-LINKS-END -->
