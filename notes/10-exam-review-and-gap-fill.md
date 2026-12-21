# 10 · Exam Review and Gap Fill

The pairs people confuse, exam-day strategy, and extra topics from the official CLF-C02 exam guide.

## Final exam review (from the PDF)

### The pairs people confuse

| Pair | What settles it |
| --- | --- |
| Region vs AZ | Region = geographic area; AZ = isolated data center(s) inside it. HA = spread across AZs |
| Scale up vs out | Up = bigger machine (hits a ceiling); out = more machines (the cloud way) |
| ELB vs Auto Scaling | ELB distributes traffic; Auto Scaling changes how many targets exist |
| Security group vs NACL | SG: stateful, per resource, allow only. NACL: stateless, per subnet, can deny |
| S3 vs EBS vs EFS | Object from anywhere; disk for one instance; shared folder for many |
| RDS vs DynamoDB | Relational SQL with joins; NoSQL key-value at scale |
| IAM user vs role | Permanent credentials vs temporary, assumed (for services and apps) |
| IAM policy vs SCP | IAM grants; SCP caps, for the whole account including root |
| CloudTrail vs CloudWatch | Who called which API vs metrics, logs and health |
| CloudTrail vs Config | Who did it vs what the config is now and how it changed |
| GuardDuty vs Inspector | Intrusion in progress vs vulnerability waiting to be exploited |
| WAF vs Shield | Malicious requests vs a traffic flood (DDoS) |
| SQS vs SNS | Queue, one consumer, pulled vs pub/sub, many subscribers, pushed |
| Reserved Instances vs Savings Plans | Commit to a specific config vs commit to $/hour with flexibility |
| Cost Explorer vs Budgets | Look back vs get warned ahead |
| Athena vs Redshift | SQL on S3 files, no infrastructure vs warehouse for heavy repeated analytics |

### Exam-day strategy

- Read the **last sentence** of the question first; it says what's actually being asked.
- Find the **qualifier**:
  - *Least operational overhead* → managed or serverless.
  - *Most cost-effective* → Spot, a lower storage tier, or a commitment plan.
  - *Highest availability* → multi-AZ.
- If two answers seem right, one is usually solving a different problem.
- **Flag and move on.** Time pressure causes more wrong answers than knowledge gaps.

## Gap fill: extra topics before the exam

Topics that often appear on the CLF-C02 but were missing or thin in the earlier chapters.

### 1. Compute options

- **EC2:** virtual servers; you manage the OS, patching and scaling.
- **General purpose (M, T):** balanced CPU and memory; web servers, small databases.
- **Compute optimized (C):** high CPU; batch processing, gaming servers, scientific modeling.
- **Memory optimized (R, X):** large datasets held in memory; in-memory databases, real-time analytics.
- **Accelerated computing (P, G, Inf, Trn):** GPUs or ML chips; machine learning, graphics.
- **Storage optimized (I, D):** high disk I/O; data warehousing, large local databases.
- **Lambda:** serverless functions, event-driven, max 15 minutes per run, pay per request and duration.
- **ECS and EKS:** run containers. ECS is AWS's own orchestrator; EKS is managed Kubernetes.
- **Fargate:** serverless compute for containers (works with ECS and EKS); no servers to manage.
- **Elastic Beanstalk:** upload your code, AWS handles provisioning, load balancing and scaling (PaaS).
- **Lightsail:** simple VPS with a fixed monthly price; for simple websites and beginners.
- **AWS Batch:** run batch computing jobs at any scale.
- **Elastic Load Balancing:** ALB for HTTP/HTTPS (layer 7), NLB for TCP/UDP and ultra-low latency (layer 4), GWLB for third-party security appliances.
- **Exam trap:** "least operational overhead" points to Lambda, Fargate or Beanstalk, not EC2.

### 2. Global infrastructure

- **Region:** geographic area with multiple AZs. Choose a Region by compliance (data residency), proximity to users, service availability and pricing.
- **Availability Zone:** one or more data centers with redundant power and networking, isolated from other AZs.
- **Edge locations:** used by CloudFront (caching) and Route 53; far more numerous than Regions.
- **Local Zones:** AWS compute and storage closer to large cities for single-digit millisecond latency.
- **Wavelength:** AWS infrastructure inside 5G telecom networks; ultra-low latency for mobile apps. *Not in the exam scope (see section 9).*
- **Outposts:** AWS hardware installed in your own data center; for hybrid setups where data must stay on-premises.
- **CloudFront:** CDN; caches content at edge locations close to users.
- **Global Accelerator:** routes traffic through the AWS global network using static IP addresses; no caching.
- **Exam trap:** caching or static content points to CloudFront; static IPs or non-HTTP traffic points to Global Accelerator.

### 3. Migration: the 7 Rs

- **Rehost (lift and shift):** move as-is, e.g. on-prem server to EC2. Fastest.
- **Replatform (lift, tinker and shift):** small optimizations without changing core code, e.g. move the database to RDS.
- **Refactor (re-architect):** rewrite to cloud-native (serverless, microservices). Most effort, most benefit.
- **Repurchase:** switch to a SaaS product, e.g. on-prem CRM to Salesforce.
- **Retire:** turn off apps that are no longer needed.
- **Retain:** keep on-premises for now (not ready, or compliance).
- **Relocate:** move a VMware environment to VMware Cloud on AWS without changes.
- **Tools:** AWS Application Migration Service (rehost servers), Migration Hub (track migrations), DMS and SCT (databases), Snow Family (offline data transfer).

### 4. Additional security services

- **Security Hub:** one dashboard for security findings from GuardDuty, Inspector and Macie, plus automated best-practice checks.
- **Detective:** investigates the root cause of findings. GuardDuty detects, Detective investigates.
- **Macie:** finds sensitive data (PII) in S3.
- **Certificate Manager (ACM):** provisions and renews SSL/TLS certificates for ELB and CloudFront, free.
- **Secrets Manager:** stores and automatically rotates database passwords and API keys.
- **KMS:** create and manage encryption keys. CloudHSM: dedicated hardware where you fully control the keys.
- **Shield Standard:** free and automatic for all customers; protects against common DDoS attacks.
- **Shield Advanced:** paid; 24/7 Shield Response Team, DDoS cost protection, advanced protection with WAF.
- **WAF:** filters web requests at layer 7, e.g. blocks SQL injection and cross-site scripting.
- **Firewall Manager:** manage WAF, Shield and security group rules across all accounts in AWS Organizations.
- **AWS Trust & Safety team (formerly the Abuse team):** report AWS resources used for spam, DDoS attacks or malware.
- **IAM Identity Center:** single sign-on for employees across multiple AWS accounts.
- **Cognito:** sign-up and sign-in for your app's customers, not employees.

### 5. Support plans: the complete list

- **Basic:** free; account and billing support, docs, re:Post, Health Dashboard, core Trusted Advisor checks.
- **Developer:** business-hours email to Cloud Support Associates; for dev/test.
- **Business:** 24/7 phone, chat and email; full Trusted Advisor checks; production system down in under 1 hour.
- **Enterprise On-Ramp:** Business plus a pool of TAMs and concierge support; business-critical system down in under 30 minutes.
- **Enterprise:** designated TAM, concierge team, Well-Architected reviews; business-critical system down in under 15 minutes.
- **Exam trap:** "designated TAM" means Enterprise; "pool of TAMs" means Enterprise On-Ramp; cheapest plan with 24/7 phone means Business.

### 6. Other services and tools

- **AWS Health Dashboard:** AWS service events, and events affecting your own resources (e.g. scheduled maintenance).
- **AWS Professional Services:** AWS experts you hire for projects. AWS Partner Network (APN): consulting and technology partners.
- **Ways to access AWS:** Management Console (browser), CLI (commands and scripts), SDKs (inside code, e.g. Python), CloudShell (browser-based CLI, already logged in; *not in the exam scope, see section 9*), infrastructure as code (CloudFormation, CDK).
- **CloudWatch:** metrics, logs and alarms (performance). CloudTrail: who did what (API calls). Config: resource configuration history and compliance. X-Ray: traces requests through an app to find slow parts.
- **Systems Manager:** manage a fleet of servers (patching, run commands, Session Manager, Parameter Store).

### 7. Billing extras

- **Pricing Calculator:** estimate cost before you build. Cost Explorer: view and forecast past and current spend. Budgets: alert when cost or usage passes a threshold.
- **Cost and Usage Report (CUR):** most detailed billing data, delivered to S3 (query with Athena).
- **Billing Conductor:** custom billing views, e.g. for resellers or chargeback to departments.
- **Compute Optimizer:** right-sizing recommendations for EC2, Lambda and EBS.
- **Cost allocation tags:** tag resources to track cost per project or department.
- **Consolidated billing (Organizations):** one bill for all accounts, combined volume discounts, no extra cost.

### 8. Other in-scope services (from the official exam guide)

- **Amazon EMR:** managed Hadoop/Spark for big data processing.
- **Amazon OpenSearch Service:** search and log analytics.
- **Amazon Quick:** BI dashboards (QuickSight family).
- **Amazon Connect:** cloud contact center (a call center in the cloud).
- **Amazon SES:** sends bulk or transactional emails.
- **Amazon ECR:** registry for container (Docker) images.
- **Amazon WorkSpaces Secure Browser:** secure browser access to internal websites.
- **AWS IoT Core:** connects IoT devices to AWS.
- **Amazon Q:** generative AI assistant for work and developers.
- **AWS License Manager:** tracks software licenses.
- **AWS Service Catalog:** catalog of pre-approved IT products that teams can launch.
- **Service Quotas:** view and request increases to service limits.
- **AWS Well-Architected Tool:** reviews a workload against the 6 pillars.
- **AWS Application Discovery Service:** maps on-prem servers and dependencies before migration.
- **Migration Evaluator:** builds the business case and TCO for migrating.
- **AWS Client VPN:** VPN for individual users. Site-to-Site VPN = office ↔ AWS.
- **AWS Directory Service:** managed Microsoft Active Directory.
- **AWS Resource Access Manager (RAM):** shares resources (subnets, Transit Gateway) across accounts.
- **AWS Elastic Disaster Recovery:** replicates servers so you can recover quickly in AWS.
- **AWS Audit Manager:** continuously collects evidence to help you audit compliance (works with Artifact and Config).
- **Amazon Kendra:** ML-powered search across your company's documents and data.
- **AWS AppSync:** managed GraphQL API service for frontend and mobile apps.

### 9. Out of scope: don't spend time on these

- **Not in the CLF-C02:** AWS Wavelength, AWS CodeDeploy, AWS CodeArtifact, AWS Device Farm, Amazon FSx for Lustre, Amazon MSK, AWS CloudShell. They are still in these notes, but they will not appear on the exam.
