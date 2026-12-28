# High Availability, Failover & Disaster Recovery

> [!abstract] Chapter Goal
> Learn how to keep a production database **online during hardware crashes, network splits, and entire cloud-region outages**—mastering **Availability Nines**, **RTO vs. RPO**, **Automatic Failover**, **Split-Brain Prevention**, and **Multi-Region Disaster Recovery (DR)** topologies.

> [!info] E-Commerce Reliability Scenario (Stage 4 — Final Stage)
> We survived the accidental `DROP TABLE orders` using PITR in [[03 - Backups & Point-in-Time Recovery]].
> **The New Crisis:** During a massive Diwali flash sale, an entire **Availability Zone (AZ)** in Mumbai loses power—killing our Primary database server instantly. Every minute of checkout downtime costs thousands of dollars. How do we stay online automatically, and what if the *entire* Mumbai region goes dark?

---

## 1. High Availability (HA)

**High Availability (HA)** is the design of a database system to remain **continuously operational and accessible** with minimal downtime—even when individual servers, disks, or network switches fail.

### Measuring Availability: The "Nines"

$$\text{Availability} = \frac{\text{MTBF}}{\text{MTBF} + \text{MTTR}} \times 100\%$$
*(where $\text{MTBF}$ = Mean Time Between Failures, $\text{MTTR}$ = Mean Time To Repair)*

| Availability Tier        | Max Downtime / Year | Max Downtime / Month | Typical Architecture                                |
| :----------------------- | :------------------ | :------------------- | :-------------------------------------------------- |
| **99% (Two Nines)**      | 3.65 days           | 7.3 hours            | Single server + manual backup restore               |
| **99.9% (Three Nines)**  | 8.76 hours          | 43.8 minutes         | Primary + Standby with basic failover               |
| **99.99% (Four Nines)**  | **52.6 minutes**    | **4.38 minutes**     | **Multi-AZ Primary + Sync Standby + Auto-Failover** |
| **99.999% (Five Nines)** | **5.26 minutes**    | **26.3 seconds**     | Multi-Region Active-Active Distributed SQL          |

### Core HA Topologies

1. **Active-Passive (Primary + Hot Standby):**
   * One **Primary** handles all writes; one or more **Hot Standbys** stay synced in another Availability Zone (AZ), ready to take over immediately.
   * *Examples:* AWS RDS Multi-AZ, PostgreSQL with **Patroni**, MySQL InnoDB Cluster.
2. **Active-Active (Multi-Primary):**
   * Multiple nodes accept writes simultaneously across AZs or Regions.
   * *Pros:* Near-zero failover time and low local write latency.
   * *Cons:* Complex write-conflict resolution (or requires Raft/Paxos consensus like **CockroachDB / Google Spanner**).

---

## 2. The Two Golden Metrics: RTO vs. RPO

Before designing any Failover or Disaster Recovery plan, the business must define two strict targets:

```text
Last Committed       Disaster                 Service Back
Backup / Sync         Strikes                    Online
──────●─────────────────X──────────────────────────●──────► Time
      ◄────── RPO ──────►◄────────── RTO ──────────►
     (Max Data Loss)          (Max Downtime)
```

| Metric  | Stands For                   | Question It Answers                                                   | Controlled By                                                                                               |
| :------ | :--------------------------- | :-------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------- |
| **RPO** | **Recovery Point Objective** | *"How much **data** (measured in time) can we afford to lose?"*       | Replication mode (**Sync** $\implies \text{RPO} = 0$; **Async** $\implies$ seconds) & WAL archive frequency |
| **RTO** | **Recovery Time Objective**  | *"How long can the database stay **offline** before we are back up?"* | Automation (**Auto-Failover** $\implies < 60\text{ s}$; **Manual Restore** $\implies$ hours)                |

* **E-Commerce Checkout Target:** $\text{RPO} = 0$ (never lose a paid order) and $\text{RTO} < 60\text{ seconds}$.

---

## 3. Failover & Split-Brain Prevention

**Failover** is the process of switching database traffic from a failed **Primary** to a healthy **Standby** node.

### Automatic Failover Pipeline (e.g., Patroni + etcd / AWS RDS Multi-AZ)
1. **Health Checks (Heartbeats):** A distributed consensus store (e.g., **etcd**, **ZooKeeper**, or **Consul**) monitors the Primary's heartbeat lease every few seconds.
2. **Leader Election:** When the Primary's lease expires (e.g., AZ-1 loses power), the remaining nodes hold a **quorum vote** to elect the most up-to-date Standby in AZ-2 as the new Primary.
3. **Promotion & Traffic Rerouting:** The Standby promotes itself to Read/Write, and the **DNS endpoint / Proxy** (PgBouncer, ProxySQL, HAProxy) seamlessly points our `orders` app servers to the new Primary.

### The Greatest Danger: Split-Brain
Suppose AZ-1 didn't actually lose power—just its **network cable** was cut.
* AZ-2 thinks AZ-1 is dead and promotes Standby 2 to Primary.
* Meanwhile, AZ-1 is still alive and thinks *it* is still Primary!
* Now **two Primaries accept conflicting writes** simultaneously $\implies$ **Split-Brain (irreversible data divergence)!**

### How to Prevent Split-Brain
1. **Odd-Numbered Quorum (Consensus):** Require a **strict majority** ($\lfloor N/2 \rfloor + 1$) of nodes (e.g., 2 out of 3 AZs) to elect or remain Primary. The isolated minority node automatically steps down to read-only.
2. **Fencing / STONITH (*"Shoot The Other Node In The Head"*):** Forcefully revoke the old Primary's network/storage access or power it off via the hypervisor/cloud API before promoting the new Primary.

---

## 4. Disaster Recovery (DR)

**High Availability (HA)** protects against **local failures** (a server crash or single AZ outage inside Mumbai).
**Disaster Recovery (DR)** protects against **catastrophic regional disasters** (an entire cloud region going offline, natural disaster, or full account compromise).

### The 4 Disaster Recovery Strategies (Cheapest $\rightarrow$ Fastest)

| Strategy                          | How It Works                                                                                                                         | Typical RPO / RTO                           |  Cost  |
| :-------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------ | :----: |
| **1. Backup & Restore**           | Ship backups + WAL archives to a second region (e.g., Mumbai $\rightarrow$ Hyderabad S3); provision servers only when disaster hits. | RPO: Minutes–Hours<br>RTO: **Hours**        |  `$`   |
| **2. Pilot Light**                | Core database replica runs continuously (minimal size) in the DR region, while app servers stay turned off until needed.             | RPO: Seconds–Minutes<br>RTO: **10–30 mins** |  `$$`  |
| **3. Warm Standby**               | A scaled-down, fully working copy of both app + DB runs in the DR region; scale up and flip DNS on disaster.                         | RPO: Seconds<br>RTO: **Minutes**            | `$$$`  |
| **4. Multi-Region Active-Active** | Full production traffic runs in **both** regions simultaneously (e.g., Mumbai + Singapore).                                          | RPO: **~0**<br>RTO: **Seconds (Near-Zero)** | `$$$$` |

> [!tip] Chaos Engineering & DR Drills
> Just like backups, **failover and DR plans rot if untested**. High-reliability teams run scheduled **Game Days** (intentionally killing the Primary in staging or off-peak production) to verify that DNS switches cleanly, connection pools reconnect, and RTO/RPO targets actually hold!

---

## Master Unit Cheat Sheet (Chapters 1–4)

| Chapter                         | Core Concepts                                                                      | Key Takeaway                                                                                                      |
| :------------------------------ | :--------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------- |
| **Ch. 1: Access & Auditing**    | AuthN, AuthZ (PoLP), RBAC Roles, RLS, Off-box Auditing                             | Verify identity, grant **least privilege** via Roles, and ship audit logs to a tamper-evident SIEM.               |
| **Ch. 2: Threats & Encryption** | SQL Injection, Parameterized Queries, TLS (`verify-full`), TDE / Column Encryption | **Parameterized Queries** stop SQLi; **TLS** secures transit; **Envelope Encryption (KMS)** secures data at rest. |
| **Ch. 3: Backups & PITR**       | Logical vs. Physical, Full/Inc/Diff, 3-2-1 Rule, PITR                              | Replication $\neq$ Backup; **Base Backup + WAL Archiving (PITR)** rewinds human errors to the exact second.       |
| **Ch. 4: HA, Failover & DR**    | Availability Nines, RTO vs. RPO, Auto-Failover, Split-Brain, Multi-Region DR       | **RPO** = max data loss, **RTO** = max downtime; use **Quorum + Fencing** to prevent Split-Brain during failover. |

---

**Previous Chapter:** [[03 - Backups & Point-in-Time Recovery]]
**Unit Complete!** Return to [[01 - Access Control & Auditing]] for revision.

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[02 - Database Replication]] — Sync vs. Async replication directly controlling RPO
- [[04 - Distributed Consistency, Transactions & Systems]] — Consensus quorums & Active-Active distributed SQL
- [[02 - Document & Search Engine Internals]] — MongoDB Replica Set automatic failover
- [[03 - Redis Internals & Distributed Architecture]] — Redis Sentinel HA failover
<!-- DBMS-LINKS-END -->
