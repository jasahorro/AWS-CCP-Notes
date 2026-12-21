# 05 · Databases: RDS, Aurora, DynamoDB and ElastiCache

Managed database services and when to use each one.

A database stores data **and answers questions about it** (queries). Think of a spreadsheet with a super-fast search, not a notebook you have to scroll through.

## The 4 services

| Service | Type | Remember it as | Use for |
| --- | --- | --- | --- |
| **RDS** | Relational (SQL), managed | Classic SQL database, AWS handles the upkeep | Standard apps, budget-friendly |
| **Aurora** | Relational (SQL), AWS-built | Faster and tougher RDS | High performance and availability |
| **DynamoDB** | NoSQL (key-value / document), serverless | A giant locker room: every locker has a key, and anything can be inside | Huge scale and traffic spikes |
| **ElastiCache** | In-memory cache | The system's short-term memory | Repeated reads, taking load off the DB |

## RDS (Relational Database Service)

- Tables linked by keys (e.g. orders.customer_id → customers), queried with **SQL**.
- Engines: **MySQL, PostgreSQL, MariaDB, Oracle, SQL Server** (plus Aurora).
- **Managed** means AWS does patching, backups and monitoring. You still own the data and the design, but you are no longer the plumber.
- **Point-in-time recovery:** restore the DB to an exact time, e.g. to just before a junior dev deleted the wrong rows.
- **Multi-AZ = availability.** A standby copy in another AZ with automatic failover (about 1–2 minutes) and the same endpoint.
- **Read replica = performance.** A read-only copy for reports and dashboards, so the main DB isn't overloaded.

## Aurora

- **MySQL- and PostgreSQL-compatible**.
- **6 copies of data across 3 AZs**. Up to **5× faster** than standard MySQL, with failover in **seconds**.
- **Aurora Serverless:** capacity scales up and down automatically with traffic.
- Rule of thumb: **RDS** = classic and cheaper, **Aurora** = speed and resilience.

## DynamoDB

- **NoSQL, serverless.** No servers to pick or patch. Flexible schema: each item can have different fields.
- **Single-digit millisecond** reads when you know the key, at any scale.
- Trade-off: no joins, and searching in ways you didn't plan is hard. Plan your questions before designing the table.
- Common uses: **shopping carts, user sessions, leaderboards, activity feeds**.

## ElastiCache

- Stores frequent answers **in memory**, so responses come back in **microseconds** and the database isn't asked the same thing 10,000 times.
- Engines: **Memcached** (simple cache) and **Redis / Valkey** (more features: leaderboards, sessions, messaging).
- Cache is **temporary** (set an expiry) and **not the source of truth**. Cache = speed, database = truth.

## Case study: 12.12 sale

- **Aurora:** orders, payments, inventory. These need **transactions** (all-or-nothing) and deep SQL reports.
- **DynamoDB:** carts, sessions, wishlists, notifications. Lots of fast, simple writes by user ID.
- **ElastiCache:** the flash-sale page that everyone views.
- **Read replica:** heavy reports for the boss. **S3:** product photos.

## Remember

- Use managed DBs instead of installing on EC2, unless you need a weird plugin or exotic engine.
- **Databases bill 24/7** even when idle, and Multi-AZ doubles compute. Delete free-tier practice DBs when done!

## CCP exam tips (beyond the video)

- *Relational, SQL, joins, transactions* → **RDS / Aurora**. *NoSQL, key-value, millisecond latency, serverless* → **DynamoDB**. *Caching, in-memory, reduce DB load* → **ElastiCache**.
- Multi-AZ = **disaster recovery / high availability**; read replicas = **read performance**. A classic trap.
- **DynamoDB Global Tables:** multi-Region replication. **DynamoDB Accelerator (DAX):** cache built for DynamoDB (microseconds).
- Other DBs you may see: **Redshift** (data warehouse, analytics), **Neptune** (graph), **DocumentDB** (MongoDB-compatible), **Timestream** (time series), **QLDB** (ledger).
- **Shared responsibility for RDS:** AWS patches the OS and DB engine. You handle data, access (security groups, IAM) and encryption settings.
