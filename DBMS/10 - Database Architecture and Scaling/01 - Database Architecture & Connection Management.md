# Database Architecture & Connection Management

> [!abstract] Chapter Goal
> Understand how applications communicate with a database server at the network and system level—comparing **Two-Tier** and **Three-Tier** architectures, tracing the hidden cost of **Connection Management**, and seeing how **Connection Pooling** prevents single-node databases from collapsing under traffic spikes.

> [!info] Running Example (Chapters 1–4)
> Throughout this unit, we will scale an e-commerce **`orders` service**. In this chapter, we start with a single primary database serving our web/mobile users and solve our very first production bottleneck: **connection exhaustion**.

---

## 1. Database Architecture

**Database Architecture** describes how the database management system (DBMS) is structured, deployed, and accessed by users and applications.

At a high level, database deployments evolve along two axes:
1. **Tiering (How clients connect):** 1-Tier (embedded, e.g., SQLite), **2-Tier**, or **3-Tier** architectures.
2. **Distribution (How data scales):**
   * **Centralized (Single-Node):** All data lives on one server (scaled vertically by adding more CPU/RAM/SSD).
   * **Distributed (Multi-Node):** Data is replicated or sharded across multiple servers (scaled horizontally—covered in Chapters 2–4).

---

## 2. Client-Server Architecture

Almost all production relational databases (PostgreSQL, MySQL, SQL Server, Oracle) use a **Client-Server Architecture** over a network (typically TCP/IP).

```text
┌───────────────────┐     SQL Query (TCP/IP)     ┌───────────────────────┐
│  Database Client  │ ─────────────────────────► │    Database Server    │
│ (App / CLI / IDE) │ ◄───────────────────────── │ (Parser, Optimizer,   │
└───────────────────┘         Result Set         │  Storage Engine)      │
                                                 └───────────────────────┘
```

* **Client:** Sends SQL requests using a database driver (e.g., `JDBC`, `psycopg2`, `mysql2`) and renders or processes the returned rows.
* **Server:** Listens on a port (e.g., `5432` for PostgreSQL, `3306` for MySQL), manages concurrency, executes queries, enforces ACID, and persists data to disk.
* **Key Benefit:** Clean separation of concerns—many clients can safely share the exact same source of truth simultaneously.

---

## 3. Two-Tier and Three-Tier Architecture

### Two-Tier Architecture
The **client application communicates directly** with the database server—there is no middle backend server.

```text
[ Desktop App / Thick Client ] ◄──── Direct DB Connection (JDBC/ODBC) ────► [ Database Server ]
```

* **Examples:** Internal desktop admin tools, BI tools (Tableau, DBeaver), legacy enterprise apps.
* **Pros:** Simple setup; very low network latency (only 1 network hop).
* **Cons:**
  * **Poor Scalability:** Every user holds a direct DB connection; 10,000 users = 10,000 DB connections (instant crash).
  * **Weak Security:** Database credentials and network access must be exposed to client devices.
  * **Scattered Logic:** Business rules live inside the client app, making updates hard to roll out.

---

### Three-Tier Architecture *(Modern Web/Mobile Standard)*
Introduces an **Application Tier (Backend API Server)** between the client and the database. Clients **never** talk to the database directly.

```text
┌────────────────────┐      HTTP / REST / gRPC      ┌──────────────────────┐      SQL (Pooled)      ┌───────────────────┐
│  Presentation Tier │ ───────────────────────────► │   Application Tier   │ ─────────────────────► │     Data Tier     │
│  (Browser / Mobile)│ ◄─────────────────────────── │ (Node / Java / Go)   │ ◄───────────────────── │ (PostgreSQL/MySQL)│
└────────────────────┘             JSON             └──────────────────────┘       Result Rows      └───────────────────┘
```

* **Pros:**
  * **High Scalability:** Stateless application servers can scale horizontally behind a load balancer while sharing a small, controlled pool of DB connections.
  * **Strong Security:** The database sits in a private subnet completely inaccessible from the public internet.
  * **Centralized Logic & Caching:** Authentication, validation, business rules, and Redis caching live in one place.
* **Cons:** Slightly more operational complexity and one extra network hop.

### Two-Tier vs. Three-Tier Comparison

| Feature | Two-Tier Architecture | Three-Tier Architecture |
| :--- | :--- | :--- |
| **Middle Layer** | None | Application / API Server |
| **DB Exposure** | Direct client-to-DB access | Hidden inside private network |
| **Scalability** | Low (1 connection per user) | **High** (thousands of users share pooled connections) |
| **Maintainability** | Hard (logic on client machines) | **Easy** (centralized backend deployment) |
| **Best For** | Internal admin/BI tools | Public web & mobile apps (our `orders` service) |

---

## 4. Connection Management

Opening a brand-new database connection is **surprisingly expensive**—both in **latency** and in **server RAM/CPU**.

### What Happens Every Time You Open a Connection
1. **TCP 3-Way Handshake** (`SYN` $\rightarrow$ `SYN-ACK` $\rightarrow$ `ACK`).
2. **TLS/SSL Handshake** (encryption negotiation).
3. **Database Authentication** (password/token check & session setup).
4. **Server Resource Allocation:**
   * **PostgreSQL (Process-per-connection):** Forks a dedicated OS process for *every* connection (typically **$5\text{–}10\text{ MB}$ of RAM** each!).
   * **MySQL (Thread-per-connection):** Spawns an OS thread per connection (lighter than a process, but still consumes stack memory and CPU scheduling overhead).

> [!warning] The Connection Exhaustion Disaster
> Suppose our `orders` service opens a new DB connection for every incoming HTTP request.
> * During a flash sale, 2,000 users click "Checkout" at once.
> * The database hits its `max_connections` limit (e.g., `100` in PostgreSQL, `151` in MySQL) and starts rejecting requests with `FATAL: too many connections`.
> * Even if you raise `max_connections` to `5000`, the OS wastes all its CPU on **context switching** and runs out of RAM—throughput actually **drops**!

---

## 5. Connection Pooling

**Connection Pooling** solves connection overhead by maintaining a **pre-warmed cache (pool) of open, reusable database connections**.

### How It Works
1. When the app starts, the pooler opens a fixed number of DB connections (e.g., 20) and keeps them alive.
2. When an HTTP request needs to query `orders`, it **borrows** an idle connection from the pool in **microseconds** (skipping TCP, TLS, and auth!).
3. When the query finishes, the app **returns** the connection to the pool (it is *not* closed) so the next request can reuse it immediately.
4. If all 20 connections are busy, incoming requests **queue briefly** instead of crashing the database.

### Two Types of Connection Poolers

| Type | Where It Lives | Examples | Best For |
| :--- | :--- | :--- | :--- |
| **Application-Side Pooler** | Inside each backend server instance | **HikariCP** (Java), `pg-pool` (Node), SQLAlchemy Pool (Python) | Simple setups with a few backend instances |
| **External / Proxy Pooler** | Standalone middleware between all app servers and the DB | **PgBouncer** (PostgreSQL), **ProxySQL** (MySQL), **RDS Proxy** | Microservices & serverless (AWS Lambda) where hundreds of app instances would otherwise overwhelm `max_connections` |

### Proxy Pooling Modes (e.g., PgBouncer)
1. **Session Pooling:** A DB connection is assigned to a client for its entire session. *(Safest, least aggressive reuse.)*
2. **Transaction Pooling *(Most Popular)*:** A DB connection is assigned to a client **only for the duration of a single transaction**, then immediately returned to the pool. *(Allows 10,000 app connections to share just 50 real DB connections—but restricts session-level features like `TEMPORARY` tables, `LISTEN`/`NOTIFY`, session `SET` variables, and protocol-level prepared statements on PgBouncer `< 1.21`.)*
3. **Statement Pooling:** Connection is returned after every single SQL statement (breaks multi-statement transactions).

> [!tip] Rule of Thumb for Pool Sizing
> Bigger pools are **not** faster! Because a database server only has so many CPU cores and disk I/O channels, the classic HikariCP starting formula is:
> $$\text{Pool Size} \approx (\text{Core Count} \times 2) + \text{Effective Spindle Count}$$
> For a 4-core SSD database server, a pool of **10–20 active connections** often achieves *higher* throughput than 500 connections!

---

## Quick-Reference Cheat Sheet

| Concept | Core Takeaway |
| :--- | :--- |
| **Client-Server** | Clients send SQL over TCP/IP; DB server executes and returns rows. |
| **Two-Tier** | Client connects directly to DB (simple, poor scalability/security). |
| **Three-Tier** | Client $\rightarrow$ App Server $\rightarrow$ DB (secure, scalable, industry standard). |
| **Connection Overhead** | TCP + TLS + Auth + OS process/thread RAM; never open 1 connection per HTTP request. |
| **Connection Pooling** | Reuses a small, fixed pool of open DB connections to prevent `max_connections` crashes and CPU thrashing. |

---

**Next Chapter:** [[02 - Database Replication]] *(scaling read traffic and achieving High Availability with Primary-Replica Architecture, Sync vs. Async Replication, and Replication Lag).*

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[03 - Database System Structure and Architecture]] — DBMS components & application developer layer
- [[07 - Prepared Statements & SQL Transactions]] — Prepared statements & transaction-mode connection pooling
- [[01 - Access Control & Auditing]] — Securing 3-tier private subnets & database credentials
<!-- DBMS-LINKS-END -->
