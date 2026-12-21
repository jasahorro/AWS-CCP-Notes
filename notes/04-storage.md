# 04 · Storage: S3, EBS, EFS and FSx

The three kinds of AWS storage: **object (S3)**, **block (EBS)** and **file (EFS / FSx)**.

AWS has three kinds of storage you need to know: **object (S3)**, **block (EBS)**, and **file (EFS / FSx)**. If the network (VPC) is the road, storage is the warehouse at the end of that road. A great road is useless if there is nowhere to put the data.

## The 3 types at a glance

|  | S3 (object) | EBS (block) | EFS / FSx (file) |
| --- | --- | --- | --- |
| Analogy | A warehouse of labeled boxes | A hard drive or USB stick plugged into one laptop | A shared folder in the office |
| Attached to | Nothing; accessed over the internet via URL | **One EC2 instance** (usually) | **Many instances at the same time** |
| Scope | Region (copied across many facilities/AZs) | **One Availability Zone** | Many AZs (EFS) |
| You pay for | What you actually store | **The full size you provision** | What you actually use (EFS) |
| Price per GB | Cheapest | Medium | Most expensive |
| Best for | Photos, videos, PDFs, logs, backups | OS, installed apps, databases on EC2 | Shared files across servers |
| Can't do | Edit part of a file, run an OS or database | Be shared by many servers, move to another AZ easily | Save money if only one server uses it |

## 1. Amazon S3 (Simple Storage Service): object storage

- **Bucket** = container with a unique name (e.g. my-app-photos). You put **objects** (files) inside it.
- Every object has its **own URL**, so you can open it from a browser, app or phone anywhere in the world.
- In short: you drop in the whole file, give it a name, and fetch it again by that name. You never have to search inside the warehouse.
- **Why developers love it:**
  1. **Practically unlimited.** You don't reserve space; it just grows.
  2. **Cheap.** You pay only for what's actually stored.
  3. **Very durable.** AWS copies your file to many places, so it is almost impossible to lose.
- **Trade-off:** S3 is **not a hard drive**. You can't edit a small part of a file; any change replaces the whole object. So **no OS install and no running a database on S3**.
- Best for data that's **written once, read many times** (photos, videos, logs, backups). Your profile picture in any app? It is most likely sitting in object storage.

### S3 storage classes (like a staircase: the lower you go, the cheaper but the slower to retrieve)

| Class | When to use | Analogy (your house) |
| --- | --- | --- |
| S3 Standard | Accessed often; fast and always ready; most expensive | Kitchen shelf: within reach every day |
| S3 Infrequent Access | Accessed about once a month; cheaper to store, but **you pay a fee to retrieve** | Christmas decorations in the garage: reachable, but you have to get up for them |
| S3 Glacier / Glacier Deep Archive | Archives; very cheap, but retrieval takes **minutes to hours** (Deep Archive: up to a day or so) | An old yearbook in a faraway storage room: cheap to keep, slow to get back |

- **Intelligent-Tiering** (shown on the slide): moves objects between tiers automatically based on how often they're accessed.
- **Lifecycle policy:** a rule that automatically moves files down to cheaper classes as they get older (e.g. Standard → Infrequent Access after 30 days → Glacier later).

## 2. Amazon EBS (Elastic Block Store): block storage

- The **hard drive of an EC2 instance**. It holds the OS, installed programs and temp files.
- **Why not just use S3?** Speed and how it writes. EBS can change tiny parts of the disk without touching the rest. An OS and a database need that, because they make thousands of tiny changes every second.
- Example: MySQL running on your own EC2 → its data files live on **EBS**, not S3.
- **Limitations:**
  - Usually attached to **one instance only**. It is not a shared folder: ten servers can't write to it at the same time.
  - Tied to **one Availability Zone**.
  - You pay for the **full provisioned size**. Provision 100 GB but use only 5 GB? You still pay for 100 GB.
- **EBS Snapshots** (frequently asked): a point-in-time copy of the whole disk, **stored in S3**. If the server breaks, you can create a new volume from the snapshot, **even in another AZ**. This is where block and object storage work together.

## 3. Amazon EFS and FSx: file storage

- A shared folder that **many servers can mount and use at the same time**, all seeing one copy of the files.
- **EFS (Elastic File System):**
  - For **Linux**.
  - Grows and shrinks automatically; you pay only for what you use.
  - Spread across **multiple AZs**, so files survive even if one AZ goes down.
- **FSx** (for special needs):
  - **FSx for Windows File Server:** when your company uses Windows file shares.
  - **FSx for Lustre:** high-performance computing such as video rendering, ML training and scientific computing.
- **Usually the most expensive per GB** of the three, because AWS does extra work: file locking, permissions, and making sure every server sees consistent data.
- Use it only when you really need sharing. With a single server it wastes money, so use EBS instead.

## Cheat sheet: 3 questions

1. One server only, and it needs a real disk? → **EBS**
2. Whole files, reachable from anywhere in the world? → **S3**
3. Many servers need the same folder at the same time? → **EFS / FSx**

## Case study: PicHub photo-sharing app (one app, three kinds of storage)

- **User photo uploads → S3.** They're whole files that never get edited, you don't know how many will come (1,000 today, maybe 10 million later), and users can load them straight from the internet without going through your server. Faster and cheaper.
- **Each app server's OS, runtime (Node.js/Python), code and logs → EBS.** The OS needs a real disk for thousands of fast small writes, and only that one instance uses it.
- **Shared watermark logo, presets and fonts for 4 thumbnail servers → EFS.** One folder mounted on all four. Update once and all four are updated instantly, instead of fixing four separate copies.
- All of this sits inside the VPC from the last lesson. That's what architecture means: **the right tool for the right job**, not one service for everything.

## 3 common beginner mistakes

1. **Putting a database on S3.** It won't work: object storage can't do small in-place edits.
2. **Over-provisioning EBS.** Getting 500 GB when you use 20 GB means paying for 500 GB every month.
3. **Using EFS for a single server.** It costs more and gives you nothing, because there is nobody to share it with.

## Interview tips from the video

- Don't just name a service. First explain **what kind of data it is, who uses it, and how often it's read**, then conclude. Example: "User uploads are whole files read often at first, so I'd use **S3 Standard** and move them to **Infrequent Access after 30 days**."
- Talk about **trade-offs**: cheaper means slower retrieval, faster means a higher bill, shareable means paying a premium. There is no perfect storage.
- Talk about **data loss**: S3 already keeps copies across facilities. With EBS, **you** are responsible. No snapshot plus a broken volume means you have nothing to restore, so mention **automated snapshots**.

## Practice tasks (homework)

- Create an S3 bucket, upload a photo, and open it using its link.
- Launch an EC2 instance, add an extra EBS volume, mount it, and write a file to it.
- Create an EFS file system, mount it on two instances, create a file on one, and check that it appears on the other.

## CCP exam tips and common traps

These go a bit beyond the video but often come up with storage questions on the CCP exam.

- **Keyword matching:** *object, static website, backups, unlimited, 11 nines durability* → S3. *Block, boot volume, attached to EC2, database on EC2* → EBS. *Shared, concurrent access, Linux, NFS* → EFS. *Windows file shares, SMB* → FSx for Windows. *HPC, ML training* → FSx for Lustre.
- **S3 durability:** 99.999999999% ("11 nines"). S3 can also host a **static website**.
- **Glacier has 3 options, not just slow ones:** Glacier **Instant Retrieval** (milliseconds), **Flexible Retrieval** (minutes to hours), **Deep Archive** (cheapest; about 12 hours or more). Don't assume every Glacier class is slow.
- **S3 One Zone-IA:** cheaper than Standard-IA, but data lives in only one AZ. Use it for data you can recreate.
- **EBS exceptions:** most EBS volumes attach to one instance, but **io1/io2 Multi-Attach** can attach to several in the same AZ. For the CCP, the safe answer is still "EBS = one instance, one AZ."
- **Instance store vs EBS:** instance store is a disk physically on the host. It's very fast but **temporary**: data is lost when the instance stops or terminates. EBS persists.
- **Related services you might see:** **AWS Storage Gateway** (connects on-premises systems to cloud storage), **AWS Snow Family** (Snowball and similar devices for moving huge amounts of data physically), **AWS Backup** (central, automated backups across services).
- **Shared responsibility:** AWS keeps S3 durable, but **you** configure bucket permissions, encryption and EBS snapshots. Leaving a bucket public is the customer's mistake, not AWS's.
