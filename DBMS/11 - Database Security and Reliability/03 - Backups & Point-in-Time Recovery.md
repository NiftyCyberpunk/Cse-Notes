# Backups & Point-in-Time Recovery

> [!abstract] Chapter Goal
> Learn how to protect a database against catastrophic **human error**, **software bugs**, and **ransomware**—comparing **Logical vs. Physical Backups**, **Full vs. Incremental Backups**, and mastering **Point-in-Time Recovery (PITR)** to rewind a database to the exact second before a disaster.

> [!info] E-Commerce Reliability Scenario (Stage 3)
> Our e-commerce database is now locked down (Chapter 1), encrypted (Chapter 2), and replicated across Read Replicas.
> **The Disaster:** At **2:14:30 PM** on a busy Tuesday, a developer runs a cleanup script against production by mistake—executing `DROP TABLE orders;` (or `DELETE FROM orders;` with no `WHERE` clause)!
> Within 50 milliseconds, our Read Replicas faithfully replay that `DROP TABLE` too. **Replication cannot save us here—only Backups and PITR can.**

---

## 1. Database Backup

A **Database Backup** is a consistent, restorable copy of your database stored **independently** from your live servers (e.g., in an immutable AWS S3 bucket in another region).

> [!warning] Replication Is NOT a Backup!
> Replication protects against **hardware failure** (a server dying). It does **not** protect against **logical corruption** (accidental `DELETE`, bad migration, ransomware)—because replicas immediately copy the mistake!

### Logical vs. Physical Backups

| Feature                    | Logical Backup                                                            | Physical Backup                                                           |
| :------------------------- | :------------------------------------------------------------------------ | :------------------------------------------------------------------------ |
| **What It Stores**         | SQL statements (`CREATE TABLE`, `INSERT INTO ...`) or CSV data            | Raw binary disk files (`.ibd` pages, data directories, WAL/Redo files)    |
| **Tools**                  | `pg_dump`, `mysqldump`                                                    | `pg_basebackup`, `Percona XtraBackup`, LVM / EBS Volume Snapshots         |
| **Backup & Restore Speed** | **Slow** on large DBs (must re-parse SQL and rebuild all B+ Tree indexes) | **Very Fast** (raw file copy / block snapshot)                            |
| **Portability**            | **High** (works across different OSs, DB versions, or engines)            | **Low** (must match exact DB engine, major version, and CPU architecture) |
| **Best For**               | Small DBs ($< 50\text{ GB}$), migrating schemas, archiving single tables  | **Large production DBs** ($100\text{ GB}$–$100\text{ TB}$+) & PITR        |

### Cold (Offline) vs. Hot (Online) Backups
* **Cold Backup:** Shut down the database completely, copy the files, then restart. Guarantees 100% consistency, but requires **downtime** (unacceptable for our 24/7 e-commerce store).
* **Hot Backup:** Taken **while the database is live** and serving checkouts. Uses **MVCC snapshots** (for logical backups) or **WAL/Redo log capture** (for physical backups) to produce a crash-consistent copy with **zero downtime**.

### The 3-2-1 Backup Rule
* **3** total copies of your data (1 live + 2 backups).
* **2** different storage media/tiers (e.g., local SSD snapshot + cloud object storage).
* **1** copy stored **off-site** (different region/account) and **immutable** (WORM / Object Lock) so ransomware cannot delete your backups.

---

## 2. Full and Incremental Backups

Taking a 4 TB **Full Backup** every hour would destroy your disk I/O and bankrupt your cloud storage bill. Production teams combine **Full**, **Incremental**, and **Differential** backups.

### 1. Full Backup
Copies **100% of the database** every time.
* **Pros:** **Fastest, simplest restore** (just restore 1 file).
* **Cons:** Slowest to take; consumes the most storage and network bandwidth.

### 2. Incremental Backup
Copies **only the data blocks/pages changed since the LAST backup of *any* type** (whether Full or Incremental).
* **Example:** Sunday = Full; Monday = changes since Sunday; Tuesday = changes since Monday.
* **Pros:** **Fastest backup time** and **smallest storage footprint**.
* **Cons:** **Slowest, most fragile restore**—to restore Tuesday, you must restore Sunday Full + Monday Inc + Tuesday Inc in exact order. If Monday's file is corrupted, Tuesday is **unrecoverable**!

### 3. Differential Backup *(The Middle Ground)*
Copies **all data changed since the LAST Full Backup**.
* **Example:** Sunday = Full; Monday = changes since Sunday; Tuesday = *all* changes since Sunday.
* **Pros:** Faster restore than Incremental (only ever needs **2 files**: Last Full + Latest Differential).
* **Cons:** Grows larger each day until the next Full Backup.

### Backup Strategy Comparison

| Strategy         | Backup Speed | Storage Used | Restore Speed           | Restore Chain Risk                          |
| :--------------- | :----------- | :----------- | :---------------------- | :------------------------------------------ |
| **Full**         | Slowest      | Largest      | **Fastest** (1 file)    | **Lowest**                                  |
| **Incremental**  | **Fastest**  | **Smallest** | Slowest ($1 + N$ files) | Highest (chain breaks if 1 link is corrupt) |
| **Differential** | Medium       | Medium       | Fast (always 2 files)   | Low                                         |

---

## 3. Point-in-Time Recovery (PITR)

Even with nightly Full Backups, if our developer drops `orders` at **2:14:30 PM on Tuesday**, restoring Monday night's 12:00 AM backup would **permanently lose 14 hours of customer orders!**

**Point-in-Time Recovery (PITR)** lets you rewind a database to **any exact second (or transaction ID)** in the past—saving us from losing a single legitimate order.

### How PITR Works: Base Backup + Continuous WAL Archiving
PITR combines two ingredients:
1. **A Physical Base Backup:** Taken periodically (e.g., every Sunday at midnight).
2. **Continuous WAL / Binlog Archiving:** As the database runs, every completed **WAL segment** (PostgreSQL) or **Binary Log** (MySQL) is continuously shipped to durable object storage (e.g., S3) every few seconds or minutes.

```text
Sunday 00:00           Monday            Tuesday 14:14:29   Tuesday 14:14:30
[Base Backup] ════► [WAL 1] ══► [WAL 2] ══► [WAL 3 ...] ──X── [DROP TABLE orders!]
                                                    ▲
                                        STOP REPLAY HERE (PITR Target!)
```

### Step-by-Step Recovery of Our E-Commerce `orders` Table
1. **Provision a New Recovery Instance:** Never overwrite the broken production server directly until recovery is verified.
2. **Restore the Base Backup:** Copy Sunday's physical base backup onto the recovery instance.
3. **Configure Recovery Target:** Tell PostgreSQL (`postgresql.conf` + an empty **`recovery.signal`** file in the data directory on PostgreSQL 12+) to stop **1 second before the mistake** *(in MySQL, PITR replays **Binary Logs** via `mysqlbinlog` rather than circular InnoDB Redo Logs)*:
   ```ini
   # postgresql.conf (+ create empty `recovery.signal` in $PGDATA)
   restore_command = 'aws s3 cp s3://my-ecom-wal-archive/%f %p'
   recovery_target_time = '2026-12-26 14:14:29 IST'
   recovery_target_action = 'promote'
   ```
4. **Replay WAL Logs:** The database automatically downloads and replays every WAL record from Sunday 00:00 up to **14:14:29**, reconstructing every single legitimate order placed on Tuesday—and stops right before `DROP TABLE orders;`!
5. **Verify & Cut Over:** Verify the `orders` row count, then promote the recovered instance (or export the `orders` table back into production).

> [!tip] The Golden Rule of Backups
> **An untested backup is not a backup.** Schedule automated monthly **Restore Drills** to spin up a staging server from your latest backup + WAL archive and verify that recovery actually works!

---

## Quick-Reference Cheat Sheet

| Concept                    | Core Takeaway                                                                                                              |
| :------------------------- | :------------------------------------------------------------------------------------------------------------------------- |
| **Replication vs. Backup** | Replication survives **server crashes**; Backups survive **human error & ransomware**.                                     |
| **Logical vs. Physical**   | **Logical** = SQL dump (portable, slow); **Physical** = raw pages (fast, needed for PITR).                                 |
| **3-2-1 Rule**             | **3** copies, **2** media types, **1** off-site & immutable.                                                               |
| **Full / Inc / Diff**      | **Full** (fast restore), **Incremental** (smallest/fastest backup, long restore chain), **Differential** (2-file restore). |
| **PITR**                   | **Base Backup + Continuous WAL/Binlog Archiving** $\implies$ replay logs and stop 1 second before the disaster.            |

---

**Previous Chapter:** [[02 - Query Defense & Data Encryption]]
**Next Chapter:** [[04 - High Availability, Failover & Disaster Recovery]] *(availability "nines", RTO vs. RPO, automatic failover, split-brain prevention, and multi-region Disaster Recovery).*

<!-- DBMS-LINKS-START -->
---
## Related Notes
- **Hub:** [[00 - DBMS MOC]]
- [[03 - Logging & Crash Recovery]] — WAL files powering both crash recovery and PITR
- [[04 - InnoDB Storage Engine Internals]] — InnoDB physical files vs. MySQL Binary Logs for PITR
- [[02 - Database Replication]] — Why replication propagates accidental DROP TABLE
- [[03 - Redis Internals & Distributed Architecture]] — RDB snapshots & AOF persistence in Redis
<!-- DBMS-LINKS-END -->
