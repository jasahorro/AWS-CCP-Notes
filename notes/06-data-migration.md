# 06 · Data Migration: DMS, SCT and Snowball

How to move databases and large amounts of data to AWS while the business keeps running.

Most companies already have data, so the real question is **how to move it to AWS while the business keeps running**. It is like moving house, but for a store that stays open 24/7.

## The 3 tools

| Tool | Role | Remember it as |
| --- | --- | --- |
| **DMS** (Database Migration Service) | Moves the **data** | The data's delivery rider |
| **SCT** (Schema Conversion Tool) | Converts the **schema** (tables, rules, stored procedures) when engines differ | Interpreter / translator |
| **Snowball** (Snow Family) | Moves **huge data physically** | A box AWS ships to your office |

## DMS

- The **source DB stays live during migration**, so downtime is **minimal**: minutes, not weeks.
- Works in 2 parts: (1) a **full load** of the existing data, then (2) **ongoing replication (CDC)** of new changes, until you switch over.
- **Homogeneous** (same engine, e.g. Oracle → Oracle) = easy. **Heterogeneous** (e.g. Oracle → PostgreSQL) = you need **SCT** first.

## SCT

- Converts the **structure**: schema, stored procedures, code. **SCT = the skeleton, DMS = the actual data.**
- Gives an **assessment report** first, e.g. 90% auto-convertible and 10% to fix by hand, so there are no surprises mid-project.
- Why switch engines? **Cost.** Oracle and SQL Server licenses are expensive, and PostgreSQL or Aurora can cut the bill a lot.

## Snowball

- For **hundreds of TB**, where the internet is too slow. 100 TB takes **3+ months at 100 Mbps** and about **10 days at 1 Gbps**, and it clogs the office network.
- A rugged, **encrypted** device: AWS ships it, you copy data onto it, ship it back, and AWS loads it to the cloud. Sometimes the fastest network is a truck full of hard drives.

## Decision guide

1. The internet can handle the size → **DMS** alone.
2. Different source and target engines → add **SCT**.
3. Too big for the internet → **Snowball** for the bulk, then **DMS** for the new changes.

## Case study: local bank (Oracle → Aurora PostgreSQL)

1. **SCT assessment:** 85% auto-convertible; 15% old stored procedures to rewrite by hand.
2. **Snowball** (2 devices): 20 years of historical records, shipped in a few days.
3. **DMS:** syncs live changes while the bank stays open.
4. **Cutover** at 2 AM on a Sunday: about 30 minutes of downtime, verify, then point the app to Aurora. By Monday, customers notice nothing.

Same recipe for any industry, e.g. a retailer moving SQL Server → Aurora.

## Career tip

Migration projects are a good entry point for a first cloud job. Junior tasks include running SCT reports, **validating row counts** (old vs new), checking DMS logs for errors, and following cutover runbooks. These are real experience you can put on your resume.

## CCP exam tips (beyond the video)

- *Migrate a database with minimal downtime* → **DMS**. *Different engines / convert schema* → **SCT** (often with DMS).
- **Snow Family sizes:** **Snowcone** (small, edge), **Snowball Edge** (terabytes; Storage Optimized or Compute Optimized, can run compute at the edge), **Snowmobile** (an exabyte-scale truck, now retired but may still appear in older questions).
- Other migration services: **AWS Application Migration Service (MGN)** for lift-and-shift of servers, **AWS Migration Hub** to track migrations, **AWS DataSync** for online file transfer to S3/EFS/FSx, and **Storage Gateway** for hybrid storage.
- The **7 Rs** of migration (rehost, replatform, refactor, repurchase, retire, retain, relocate) also show up on the CCP.
