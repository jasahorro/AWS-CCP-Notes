# 01 · Cloud Concepts

Core ideas behind AWS: why cloud, how it is deployed, how AWS infrastructure is laid out, and the two frameworks (Well-Architected and Cloud Adoption) that appear on the exam.

## Six benefits of cloud computing

1. **Pay only for what you use.** No upfront investment in data centers or servers. Start using services immediately, scale as you grow, and pay only for what you consume.
2. **Benefit from massive economies of scale.** Sharing infrastructure with hundreds of thousands of customers lowers costs for everyone, giving businesses of all sizes access to advanced technologies at lower rates.
3. **Stop guessing capacity.** No more unused servers or capacity limits. Scale freely based on actual demand.
4. **Increase speed and agility.** Provision resources in minutes instead of weeks, so you can experiment, innovate and iterate faster.
5. **Stop spending money running data centers.** Eliminate the overhead of managing physical infrastructure and focus on your applications and customers.
6. **Go global in minutes.** Deploy applications worldwide using AWS data centers across the globe. Select Regions close to your users for low latency and better performance.

## Deployment models

| Model | What it means | Notes |
| --- | --- | --- |
| **Cloud-based** | Everything runs in the cloud | Build new applications or migrate existing ones. Choose your level of control, from managing virtual servers to fully managed services. Example: virtual servers, databases and networking all hosted in the cloud |
| **On-premises** | Resources run in your own data center using virtualization and management tools | Also called *private cloud*. Modern virtualization maximizes hardware use and simplifies resource management |
| **Hybrid** | Cloud resources connected to on-premises infrastructure | Useful for sensitive data or specific regulatory requirements |

## Global infrastructure

AWS infrastructure is built from **Regions**: physical locations around the world. Each Region contains multiple **Availability Zones (AZs)**: isolated data centers with redundant power and networking.

This design gives **high availability** and **fault tolerance**. If one data center fails, the others keep your application running.

| Term | Meaning |
| --- | --- |
| **Region** | A geographic area containing multiple AZs |
| **Availability Zone (AZ)** | One or more isolated data centers inside a Region |
| **Local Zone** | An extension of a Region with a limited set of services, placed closer to large cities. The control center is still in the parent Region. Used for gaming, live video, hospitals and banks, and hybrid offices |
| **Edge location** | A site that holds cached copies of content close to users (used by CloudFront and Route 53) |

- **Design considerations:** speed, price and safety.
- **Rule of thumb:** choose the Region closest to your users for the lowest latency.
- **High availability in practice:** as a cloud engineer, you would place your data and servers in **2 AZs** behind a **load balancer**. If one AZ fails, users don't notice because the other one keeps serving traffic.

### How to choose a Region

1. **Users:** how close is the Region to your customers (latency)?
2. **Price:** costs differ between Regions.
3. **Services:** not every service is available in every Region.
4. **Law:** data residency and compliance rules may require data to stay in a country.

### Common entry-level interview questions

1. What is the difference between a Region and an AZ?
2. Why is a minimum of 2 AZs recommended?

## Core service categories

| Category | Purpose | Examples |
| --- | --- | --- |
| **Compute** | Run applications | EC2, Lambda |
| **Storage** | Store data | S3, EBS |
| **Networking** | Connect resources | VPC, Route 53 |
| **Databases** | Manage data | RDS, DynamoDB |
| **Security** | Control access | IAM, KMS |

## Shared responsibility model (summary)

Security in AWS is shared between AWS and the customer.

- **AWS is responsible for security *of* the cloud:** the infrastructure (hardware, software, networking, facilities).
- **You are responsible for security *in* the cloud:** your data, access controls and encryption.

Full details are in [07 · Security and Compliance](07-security-and-compliance.md).

## AWS Well-Architected Framework

A set of questions you answer about your design, grouped into **6 pillars**.

| Pillar | Ask yourself | Focus and key ideas | Common services |
| --- | --- | --- | --- |
| **1. Operational Excellence** | Can you run and monitor the system every day? | Run and monitor systems to deliver business value and keep improving. Perform operations as code, make frequent small reversible changes, anticipate failure, learn from every failure | CloudFormation, CloudWatch, Systems Manager |
| **2. Security** | Who has access to your data? | Protect information, systems and assets. Strong identity foundation, traceability (logging and auditing), security at all layers (defense in depth), protect data at rest and in transit | IAM, CloudTrail, GuardDuty, KMS |
| **3. Reliability** | If something breaks, how does it recover? | A workload performs its intended function, handles failures gracefully and recovers quickly. Recover automatically, test recovery procedures, scale horizontally, stop guessing capacity | CloudWatch, Auto Scaling, ELB, Route 53, AWS Backup |
| **4. Performance Efficiency** | Are you using the right size and type of resources? | Use IT and computing resources efficiently and keep that efficiency as demand changes. Democratize advanced technologies, go global in minutes, use serverless, experiment with instance types | Lambda, CloudFront, Compute Optimizer |
| **5. Cost Optimization** | Are you paying only for what you need? | Avoid and eliminate unneeded costs. Cloud financial management, a consumption model (per minute, per hour), measure efficiency, stop spending on undifferentiated heavy lifting | Cost Explorer, Budgets, Trusted Advisor, Savings Plans / Reserved Instances |
| **6. Sustainability** *(newest)* | What is the effect on the environment? | Minimize environmental impact and energy use. Understand your impact, maximize utilization, use energy-efficient hardware and software, use managed services | Graviton processors, Customer Carbon Footprint Tool, EC2 Auto Scaling |

## AWS Cloud Adoption Framework (CAF)

When you migrate to the cloud there are critical planning tasks, many groups of stakeholders and best practices to consider. The CAF brings AWS experience and best practices to companies preparing to migrate. It provides tools to accelerate the migration journey, organize resources and align management during the transition.

**Benefits**

- Reduce business risk and improve sustainability
- Grow revenue by creating new products and services
- Reduce operational costs and increase productivity
- Improve customer experience

**Use cases**

- Migrate legacy infrastructure and applications
- Migrate and optimize business processes and operations
- Create new business models with the move to the cloud

### The six perspectives

The CAF has six focus areas (**perspectives**) because several groups of stakeholders and parts of the business must be considered in migration planning.

| Perspective | Core question | Focus | Common roles |
| --- | --- | --- | --- |
| **Business** | Why do we move to the cloud? | Make sure IT aligns with business needs and IT investments link to key business results. Build a strong business case and prioritize cloud initiatives | Business managers, finance managers, budget owners, strategy stakeholders |
| **People** | Who works on it, and what should they learn? | Organization-wide change management for successful adoption. Evaluate structures and roles, assess new skill and process requirements, identify gaps | Human resources, staffing, people managers |
| **Governance** | Who governs the cost? | Skills and processes that align IT strategy with business strategy. Update staff skills and processes to maintain business governance in the cloud | CIO, program managers, enterprise architects, business analysts, portfolio managers |
| **Platform** | What does the setup look like? | Principles and patterns for implementing new solutions and migrating on-premises workloads. Use architectural models to understand and communicate IT systems | CTO, IT managers, solutions architects |
| **Security** | Who has access? | Meet security objectives for visibility, auditability, control and agility. Structure the selection and implementation of security controls | CISO, IT security managers, IT security analysts |
| **Operations** | How do we know the system is healthy every day? | Enable, run, use, operate and recover IT workloads to the level agreed with business stakeholders. Define how business is conducted day to day, quarter to quarter and year to year | IT operations managers, IT support managers |

### The four transformation phases

An iterative, sequential lifecycle for moving to the cloud:

1. **Envision:** identify transformation opportunities and link them to strategic business objectives.
2. **Align:** pinpoint capability gaps, cross-organizational dependencies and stakeholder readiness.
3. **Launch:** deliver small pilot projects into production to prove incremental business value.
4. **Scale:** expand successful pilots across the organization and sustain the benefits.

### Three usual migration strategies

- **Lift and shift** (rehost): move as-is.
- **Replatform:** small optimizations without changing core code.
- **Refactor:** rewrite to be cloud-native.

See the full list of **7 Rs** in [10 · Exam Review and Gap Fill](10-exam-review-and-gap-fill.md).
