# 09 · Cost, Billing and Support

Cloud economics, pricing models, cost management tools, AWS Organizations, support plans and partners.

## 1. Cloud economics

The boss always asks "How much does this cost?" Knowing the cost is half the job.

| Concept | Meaning |
| --- | --- |
| **CapEx → OpEx** | CapEx: big upfront purchase (servers, aircon, generator, licenses, room) before earning a peso. OpEx: pay monthly as you use it, like a water and electricity meter |
| **Pay-as-you-go** | Per second, hour, GB or request, like a parking meter. Failed experiments are cheap, so you experiment more |
| **Economies of scale** | Millions of customers share the costs and AWS buys hardware in bulk, which is why AWS keeps cutting prices |
| **Stop guessing capacity** | Auto Scaling ends the over-buy (wasted servers) vs under-buy (site down at Christmas) problem |
| **TCO (Total Cost of Ownership)** | The server price is only the tip of the iceberg. Add power, cooling, floor space, hardware refresh every 3–5 years, and **staff time** |
| **Fixed → variable expense** | Cost follows usage: low bill in quiet months, higher bill when sales (and revenue) grow |
| **Speed / agility** | Starting in a week instead of 3 months is itself money |

### Cloud is not automatically cheaper. Common traps:

1. **EC2 left running** after a test.
2. **Unattached EBS volumes** still billing after the server is deleted.
3. **Over-provisioned databases** (like a bus for 3 people).
4. **Data transfer**: data in is usually free; **data out** or across Regions is charged.

- **FinOps:** cost is a team responsibility, not just finance's. Cost is part of the design, not an afterthought.
- **Two stories:** a 3-person startup started for a few thousand pesos instead of ₱1M of servers, and the bill grew with revenue. Another team forgot a demo environment for 2 months and the bill beat their monthly budget with zero users.

## 2. Pricing models and storage tiers

Same server, same specs: one person pays $100 and another pays $30. The only difference is **how they buy**.

### The 3 cost drivers

- **Compute:** how long it runs (like an electricity meter). Turn off what you don't use.
- **Storage:** GB per month, for as long as the data is there.
- **Data transfer:** **in = usually free, out = charged** (like a store that is free to enter but charges you to leave). Streaming to users is often the biggest hidden cost of a video or photo app.

### EC2 purchase options (like looking for a place to live in a big city)

| Option | Analogy | Commitment / discount | Use for |
| --- | --- | --- | --- |
| **On-Demand** | Hotel, pay per night | None; most expensive per hour | Testing, new or unpredictable apps |
| **Reserved Instances** | 1- or 3-year lease | Up to ~70% off; **you pay even if unused**. **Standard** (biggest discount, fixed type) vs **Convertible** (can change instance family, slightly less discount) | Steady, predictable workloads |
| **Savings Plans** | Lease where you can switch units | Commit to **$ per hour** for 1 or 3 years. **EC2 Instance SP** (one family, one Region) vs **Compute SP** (covers **EC2, Fargate and Lambda**) | Steady usage with flexibility |
| **Spot** | A vacant room: very cheap, but you can be kicked out | Up to ~90% off; **2-minute warning** when AWS reclaims it | Interruptible work: batch, video encoding, CI builds. Never for prod sites or DBs |
| **Dedicated Hosts** | A whole building to yourself | Most expensive | **Compliance** or **existing licenses tied to physical servers** |

**Rule:** the bigger the commitment, the bigger the discount.

### S3 storage classes: cheaper storage means slower or pricier retrieval

| Class | Use for |
| --- | --- |
| **Standard** | Frequent access; free retrieval; priciest storage |
| **Intelligent-Tiering** | **Unknown access pattern**; AWS moves objects for a small monitoring fee (like having a helper) |
| **Standard-IA** | Infrequent access but needed fast; retrieval fee; 3 AZs |
| **One Zone-IA** | Like Standard-IA but **1 AZ** and cheaper; only for data you can recreate |
| **Glacier Instant Retrieval** | Archive with **millisecond** access (e.g. medical images opened quarterly) |
| **Glacier Flexible Retrieval** | Archive; minutes to hours |
| **Glacier Deep Archive** | **Cheapest**; **12–48 hours**; legal records kept 7–10 years |

- Ask: *How often will it be opened?* and *How fast is it needed?*
- **Lifecycle policy:** e.g. 30 days → IA, 90 days → Glacier, 1 year → Deep Archive or delete. The biggest easy win in cost optimization.
- **EBS:** SSD (fast, for DBs) vs HDD (big sequential files). **Stopping EC2 doesn't stop EBS or snapshot charges.**

### Free tools

- **AWS Free Tier:** some services are always free up to a limit; others are free for 12 months. Still set a billing alert.
- **AWS Pricing Calculator:** estimate the monthly bill **before** deploying. No account needed.

**Example: video app.** Always-on web servers → **Savings Plan**. Nightly encoding → **Spot**. New uploads → **S3 Standard**, then a lifecycle rule moves them to **Glacier** after 90 days. Same app, but the bill is half or less.

## 3. Cost management tools

By default the bill is one big number. You can't control what you don't measure.

| Tool | Analogy | What it does |
| --- | --- | --- |
| **Cost Explorer** | **Rear-view mirror** (looks back) | Charts spend over time, broken down **by service, Region, account and tag**. Answers "why did the bill go up?" Includes a **forecast**. A report, not an alarm |
| **AWS Budgets** | **Headlights** / alarm clock (looks ahead) | You set a threshold, and it alerts by **email or SNS** (then Slack, Lambda or SMS). **Actual** vs **forecasted** alerts. Also **usage budgets** and **RI / Savings Plan utilization** budgets |
| **Cost Allocation Tags** | A name label on a packed lunch | Key-value labels like Project=payroll, Environment=prod, Owner=team-a. **AWS-generated** (e.g. aws:createdBy) vs **user-defined**. **Must be activated in the Billing console**, and they only apply going forward |
| **Cost and Usage Report (CUR)** | Raw receipt | The most detailed line-by-line, hourly data, delivered to **S3**. Analyse it with Athena, QuickSight or Excel |
| **Cost Anomaly Detection** | ML-powered tattletale | Learns your normal spend and alerts on unusual spikes |

- **Decide your tagging policy before deploying.** Pick 3–4 tag keys and agree on them as a team; retro-tagging is painful.
- **Pattern:** tags tell you **who**, Cost Explorer tells you **why**, Budgets tells you **early**.
- **Story:** 3 teams shared one account with no tags and no budgets. The bill doubled from $8k to $16k, and finding the cause (a forgotten test cluster) took weeks of blame. With tags, Cost Explorer grouped by project finds it in 5 minutes. A forecasted budget alert would have caught it on day 2.
- **Career tip:** cost visibility (tagging, budgets, alerts) makes a great first project, and managers notice money saved.

## 4. AWS Organizations and consolidated billing

### Why companies use many accounts

1. **Blast radius isolation:** each account is a room with thick walls. A mistake in dev doesn't reach prod.
2. **Clear security boundaries:** no access between accounts by default.
3. **Cost per team:** people forget tags; accounts split costs automatically.
4. **Compliance:** put sensitive data (payments, health) in its own account so the auditor checks just that box.

### AWS Organizations

| Feature | What it means |
| --- | --- |
| **Management account** | Like a parent: pays the bill and sets the rules. **Run no workloads in it** |
| **Member accounts** | Where the actual apps, DBs and storage live |
| **Organizational Units (OUs)** | Folders that group accounts (e.g. Non-prod, Prod). Rules on an OU apply to every account inside |
| **Consolidated billing** | **One bill** for all accounts, still with a per-account breakdown |
| **Volume discounts** | Usage is combined (like buying by the piece vs by the sack). E.g. 10 accounts × 5 TB = 50 TB reaches cheaper tiers |
| **Shared RIs / Savings Plans** | One account's unused commitment discount can be used by other accounts, so nothing goes to waste |
| **SCPs** | Guardrails: **IAM grants, an SCP limits** (like a ceiling). Even a member account's **root user** can't exceed them. E.g. allow only the Singapore Region, block disabling CloudTrail, block huge instance types |
| **Control Tower** | Guided setup of a best-practice multi-account environment (OUs, logging and guardrails ready made) |

- Account structure is both a **cost decision** and a **security decision**.
- **Story:** a 50-person company split into dev, staging and prod accounts. Consolidated billing reached a discount tier no single account could, an SCP blocked every Region except Singapore, and finance spotted that dev was the most expensive account because of a test server left on all weekend.

## 5. Support plans and the AWS Partner Network

Support is like car insurance: same car, the difference is **how fast help arrives**. Documentation, forums and whitepapers are free for everyone. **What you pay for is response time, channels and proactive guidance.**

|  | Basic | Developer | Business | Enterprise |
| --- | --- | --- | --- | --- |
| Cost | **Free** (every account) | Low monthly fee | % of spend, with a minimum | Highest |
| Technical help | **None** (only account and billing support) | **Email, business hours**, support associate | **24/7 phone, chat and email** | 24/7, plus a **dedicated Technical Account Manager (TAM)** |
| Production down | — | — | under 1 hour | under 1 hour |
| Business-critical down | — | — | — | **under 15 minutes** |
| Trusted Advisor | Core checks | Core checks | **Full checks** | **Full checks** |
| Extras | Docs, whitepapers, re:Post | General guidance | Production guidance, third-party software support | **Well-Architected reviews**, **concierge** (billing and account) |
| Best for | Learning | Experiments, dev/test | **Production** | **Business-critical** |

- **Enterprise On-Ramp** sits between Business and Enterprise (business-critical response under 30 minutes, a pool of TAMs).
- Memorize the pattern, not the table: higher tier = faster response, more channels, more proactive help.

### Trusted Advisor

Like a mechanic checking your car ("your tires are bald"). **5 categories:** **cost optimization, performance, security, fault tolerance, service limits**. A few free core checks (mostly security); the **full set needs Business or Enterprise**. Great for finding idle instances, unused disks and open resources.

### Free learning resources

**AWS Documentation**, the **Well-Architected Framework** (design best practices), **re:Post** (official Q&A community), **AWS Skill Builder** (free courses).

### Partners and Marketplace

|  | What it is |
| --- | --- |
| **Consulting Partners** | Firms that design, build and manage AWS for clients (like a house contractor). **Many PH companies hiring cloud engineers are AWS partners** |
| **Technology Partners** | Make software that runs on or integrates with AWS (security, monitoring, databases) |
| **AWS Marketplace** | App store for enterprise software; charges go on **your AWS bill**, so no separate procurement |

**Story:** an e-commerce site went down at 2 AM. On **Basic** support there was no one to call and 6 hours of lost sales. On **Business** support they were talking to an engineer within minutes and fixed a maxed-out **service limit** in under an hour. Twist: Trusted Advisor had flagged that limit 3 weeks earlier and nobody read it. Proactive beats reactive.

### Next steps after the course

- Practice in the Free Tier (with a billing alarm)
- Build one small end-to-end project (e.g. a static site on S3)
- Take the Cloud Practitioner exam, then Solutions Architect – Associate
