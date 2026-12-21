# 07 · Security and Compliance

Shared responsibility, IAM, auditing, active defense, encryption and compliance.

## 1. Shared Responsibility Model

**AWS = security OF the cloud. You = security IN the cloud.** Only one word separates them (*of* vs *in*), but everything depends on it.

| AWS handles | You handle |
| --- | --- |
| Physical data centers (guards, biometrics, fences) | Your **data** and how you classify it |
| Hardware, global network, **hypervisor** | **IAM**: who gets access |
| Patching the managed service itself | OS patching (on EC2), firewall and security group config |
| AZ and Region resilience, disposal of old disks | **Encryption** choices, your app and code |

- **Condo analogy:** the building owner handles the gate, guards, CCTV and structure. But you lock your own unit's door and decide who gets a key. Left it open and something went missing? You can't blame the lobby guard.
- **The line moves by service:** the more managed the service, the less you own.
  - **EC2 (IaaS):** you patch the OS, configure the firewall, install apps. Most responsibility.
  - **RDS:** AWS patches the DB engine and the OS under it. You handle schema, access and encryption.
  - **Lambda / Fargate:** only your code, permissions and data.
  - **Never zero:** data and access are always yours.
- **Most breaches are customer misconfigurations:** S3 buckets left public, and credentials hardcoded in code that ends up on GitHub. In the startup example, a bucket was opened to the public "just to make it work," nobody closed it, and customer IDs leaked. AWS had zero downtime that day.
- **Interview one-liner:** "Security *of* the cloud is AWS. Security *in* the cloud is me."

## 2. IAM and root account security

**IAM (Identity and Access Management)** answers: *Who are you? What can you do? Where?* Analogy: AWS built the office building; you hand out the IDs and decide which doors each ID opens.

| Building block | What it is | Remember |
| --- | --- | --- |
| **User** | One real person: username, password, console login | One person, one user. Never share. Permanent credentials |
| **Group** | A basket of users | Attach permissions to the group, not to each person. A new hire joins the group and gets the right access |
| **Role** | No owner, no password. **Temporary** credentials that expire | Like a jacket on a hook: put it on, do the job, hang it back. Used by **AWS services** (e.g. EC2 → S3) or **other accounts** |
| **Policy** | A **JSON** document: who, which action, on which resource | e.g. Allow + s3:GetObject on one bucket only |

- **User vs role (interview favourite):** user = your own car key (opens everything); role = valet key (limited, temporary). A role is safer because a stolen role credential expires quickly.
- **Permission rules:** **denied by default** (a new IAM user can do nothing) → an Allow grants → **an explicit Deny always wins**. Even ten Allows lose to a single Deny.
- **Least privilege:** give only the minimum needed. Ask yourself: "If these credentials were stolen tonight, how much damage could they do?"
- **#1 beginner mistake:** attaching **AdministratorAccess** "just to make it work" and never removing it.

### Root user

- The email you signed up with. **Unlimited power, and policies can't restrict it.** Only root can close the account, change billing, or change the support plan.
- Like the title deed to a property: keep it in the vault and use it only 2–3 times a year.
- **Root checklist:**
  1. Enable **MFA** on root (5 minutes; the biggest security win in AWS).
  2. **No root access keys**. Delete any that exist.
  3. Don't use root for daily work.
  4. Create an **admin IAM user with MFA** and use that instead.
- **IAM Identity Center:** one login for many AWS accounts, using temporary credentials. The modern way for big organizations.
- IAM is the most important security control: if IAM is wrong, the attacker just logs in as you and the other tools can't help.

### The $47,000 story

A developer pushed code to GitHub with an access key that had **admin access**, given earlier "just to make it work." Bots found it in **4 minutes** and launched crypto-mining servers in many Regions. The bill was about $47k overnight. With a **read-only key for one bucket**, the same leak would mostly have hit *Access denied*. **MFA makes getting in hard; least privilege keeps the damage small.**

### Homework

- Enable MFA on root
- Check for and delete root access keys
- Create an admin IAM user with MFA
- Review policies for forgotten AdministratorAccess

## 3. Governance and auditing: CloudTrail, Config, Artifact

IAM says what's *possible*. Governance shows what *actually happened*, and lets you **prove it** to an auditor.

| Service | Role in the office-building analogy | Answers | Key points |
| --- | --- | --- | --- |
| **CloudTrail** | CCTV / logbook | **Who** did what, when, from where? | Records every **API call** (console clicks, CLI and apps are all API calls): who, which action, when (to the second), IP and Region. Used for troubleshooting, security investigations and audit evidence. Records only; it doesn't complain |
| **AWS Config** | Building inspector with a checklist | Is the **setup correct**, and **what changed**? | (1) Tracks each resource's configuration **history over time** (e.g. a bucket that was private, then public, then private again). (2) **Rules** such as "no public buckets" or "EBS must be encrypted." Violations show as **non-compliant**, can alert you, and can be **auto-remediated** |
| **AWS Artifact** | Filing cabinet of certificates | Can we **prove AWS's part** to an auditor? | Self-service download of AWS compliance reports: **SOC 1/2, ISO 27001, PCI DSS**. Covers AWS's side only; your side is proven with CloudTrail and Config |

- **CloudTrail = action, Config = condition.** Config raises the alarm ("a bucket just became public"), CloudTrail shows who did it ("a developer, 2 AM, from his laptop"). Together they tell the full story.
- **AWS Organizations:** many accounts (dev, test, prod) under one roof with **one bill** and shared rules.
- **SCPs (Service Control Policies):** guardrails, like a fence or the side rails in bowling. Even an admin in the account can't go past them. Examples: only approved Regions; nobody can turn off CloudTrail.
- **Fintech audit story:** the auditor asked 3 questions. "Who changed the DB on March 14?" → CloudTrail (answered in 5 minutes). "Prove encryption stayed on all year" → Config report. "Data center certifications?" → Artifact download (2 minutes). Set these up **before** the auditor arrives.
- **Practical habit:** turn on CloudTrail on day one, even for personal accounts. It can't travel back in time: what wasn't recorded yesterday is gone.
- **Exam keywords:** *who did it* → CloudTrail. *Is the config correct / what changed* → Config. *Compliance report or certificate* → Artifact. *Control many accounts* → Organizations + SCP.

## 4. Active defense: GuardDuty, Inspector, WAF, Shield

CloudTrail and Config show what happened **after** the fact, like checking the CCTV the next day. These four services guard you **while** something is happening.

| Service | Analogy | What it does | Remember |
| --- | --- | --- | --- |
| **GuardDuty** | Guard watching CCTV inside the building | **Threat detection.** Uses ML and known-bad IP lists to analyse **CloudTrail, VPC Flow Logs and DNS logs**. Raises **findings** (low/medium/high), e.g. an EC2 instance talking to a malware IP, a key used from another country at 3 AM, or brute-force logins | **One click, no agents.** Detects only and doesn't block; you or automation respond |
| **Inspector** | Inspector checking for open windows and broken locks | **Vulnerability scanning** of **EC2, ECR container images and Lambda**. Finds **CVEs** (publicly known bugs) and **unintended network exposure** (e.g. a DB open to the internet) | Scans continuously, including newly announced CVEs |
| **WAF** (Web Application Firewall) | Guard checking bags at the door | Filters web requests: **SQL injection, XSS, bad bots**, **rate limiting** (e.g. an IP with 2,000 requests in 5 minutes), **geo-blocking**, IP blacklists, **managed rule groups** | Attaches to **CloudFront, ALB or API Gateway**. Layer 7 |
| **Shield** | Flood barrier outside | **DDoS protection**: millions of fake visitors flooding the site | **Standard: free and automatic** for everyone. **Advanced: paid**, adds the 24/7 Shield Response Team and **cost protection** for scaling bills during an attack |

- **GuardDuty vs Inspector (common confusion):** GuardDuty catches an attacker **already acting** (reaction). Inspector finds the **open door before** anyone comes in (preparation). You need both.
- **Layering:** Shield absorbs the flood → WAF blocks bad requests → GuardDuty smells an intruder inside → Inspector reduces the holes. Many thin walls, not one big wall.
- **Shoe-store midnight sale story:** Shield kept the site up during a DDoS. WAF blocked SQL injection in the coupon field. GuardDuty flagged a stolen key used from abroad, which was disabled within an hour. Inspector found the cause: an EC2 instance unpatched for 3 months, with a critical CVE and an open port, and the key sitting in a config file there. **No single service is enough.**
- **Why use AWS's tools:** 24/7 security monitoring in-house means three shifts of people, tools and training. GuardDuty gives small companies enterprise-level defense in one click.
- **Career tip:** cloud security roles are in demand in the Philippines. Practice by turning on GuardDuty and Inspector in a free-tier account and reading the findings daily.

## 5. Hands-on demos (console walkthroughs)

**Securing root and creating an IAM user**

1. On the sign-in page, choose **Root user** (sign-up email + password + email OTP) or **IAM user**.
2. Set up **MFA on root** with a security key, a hardware token, or an **authenticator app**: scan the QR code, then enter **two consecutive codes**.
3. Open **IAM** (not IAM Identity Center) → **Users → Create user** (e.g. admin) → tick **console access** → set a password.
4. Attach a permission policy. The demo used **AdministratorAccess** to keep it simple, but in real work follow least privilege.
5. Add **MFA to the IAM user too**, then sign in as that user for daily work.

**Auditing in the console**

- **CloudTrail → Event history:** shows sign-ins and every action, with who did it and when. The instructor's story: a critical resource got deleted, and CloudTrail proved who actually did it (and it was not the person everyone suspected).
- **AWS Config dashboard:** counts of compliant and non-compliant resources, plus a **resource inventory** (e.g. how many EC2 instances of each type).
- **AWS Artifact → Reports:** download AWS compliance documents such as **PCI DSS** (for card payments, important for banks) and **SOC 2**.

## Exam cheat sheet: which service answers which question?

| When someone asks… | Answer |
| --- | --- |
| Who deleted that database? | **CloudTrail** |
| Was this bucket ever made public? What changed? | **AWS Config** |
| Can we show the auditor our SOC 2 / ISO / PCI report? | **AWS Artifact** |
| Is the app healthy right now? Metrics, alarms | **CloudWatch** |
| Is someone using our credentials from another country? | **GuardDuty** |
| Which servers are missing security patches? | **Inspector** |
| How do we block SQL injection or XSS on our site? | **WAF** |
| The site is flooded with traffic (DDoS) | **Shield** |
| Is personal data sitting in an S3 bucket? | **Macie** |
| Where should the database password live? | **Secrets Manager** |
| Who manages the encryption keys? | **KMS** (CloudHSM for strict regulations) |
| How do we stop teams from using unapproved Regions? | **SCP** in AWS Organizations |
| How does Lambda or EC2 get access to S3? | **IAM role**, never an access key |
| Are we following best practice, and what is it costing us? | **Trusted Advisor** |

### Quick contrasts (common exam traps)

- **CloudTrail vs Config:** CloudTrail = CCTV footage (*who* and *what they did*). Config = inventory and inspection report (*what the resource looks like* and *what changed*).
- **GuardDuty vs Inspector:** GuardDuty **detects** threats already happening, by reading logs. Inspector **finds vulnerabilities** before anyone exploits them.
- **WAF vs Shield:** WAF blocks bad *requests* (Layer 7: SQL injection, XSS, bots). Shield absorbs *floods* (DDoS). Shield Standard is free and automatic; Advanced is paid and adds a response team and cost protection.
- **IAM policy vs SCP:** an IAM policy *grants* permissions. An SCP only *caps* them, and it even binds the root user of a member account.
- **Permission logic:** denied by default → an explicit Allow grants → an **explicit Deny always wins**.
- **How they layer:** Shield absorbs the flood → WAF blocks the bad request → GuardDuty detects the intrusion → Inspector finds the weakness → CloudTrail and Config show what was done.

### Encryption

- **At rest:** S3, EBS and RDS encryption, backed by **KMS**. Turn it on at creation.
- **In transit:** TLS/HTTPS; VPN or Direct Connect for office-to-AWS traffic.
- **Keys:** AWS-managed keys (easy default) → customer-managed KMS keys (you control rotation) → **CloudHSM** (dedicated hardware, strict compliance).

### Compliance terms

- **SOC 1/2/3, ISO 27001, PCI DSS** (card payments), **HIPAA** (US health data), **GDPR** (EU), **Data Privacy Act of 2012** (Philippines). Get AWS's reports from **Artifact**.
- **Data residency:** data must stay in a certain country, which decides your Region.
- Compliance is **inherited** for the layers AWS runs and **earned** for the layers you run.
