# 02 · Compute and Scaling

AWS deployment and compute services: EC2, containers, serverless, and how systems scale and stay online.

**Quick map**

| Service | One-liner |
| --- | --- |
| **EC2** | Virtual computer |
| **ECS** | AWS-native container orchestration |
| **EKS** | Managed Kubernetes |
| **Fargate** | Run containers without managing servers |
| **Lambda** | Run a function on demand (serverless) |
| **ELB** | Load balancer that spreads traffic |

## EC2 (Elastic Compute Cloud)

An EC2 instance is a virtual server. The main building blocks are instance types and families, EBS storage, the operating system (via an AMI) and security groups.

### Instance type names

Example: `m5.xlarge`

| Part | Meaning |
| --- | --- |
| `m` | Family |
| `5` | Generation |
| `xlarge` | Size |

### Instance families

The family matters because speed and cost depend on it. The shortcut for choosing one is to ask: **"What is my bottleneck?"**

| Family | Type | Good for | Notes |
| --- | --- | --- | --- |
| **T** | Burstable | Personal blog, small website, dev and test servers | Small and low cost. Not for heavy workloads |
| **M** | General purpose | Web apps, backend APIs, small to medium databases, enterprise apps | Balanced CPU and memory |
| **C** | Compute optimized | Video encoding, batch processing, high-traffic web servers, scientific modeling, gaming servers | Powerful CPU, small RAM |
| **R** | Memory optimized | In-memory databases, caching, real-time analytics, big data processing | The opposite of C |
| **G / P** | Accelerated (GPU) | Machine learning training and inference, 3D rendering, video transcoding | High cost |

### EBS (Elastic Block Store)

The **disk of your instance** is EBS.

An **EBS snapshot** is a point-in-time, incremental backup of the data on an EBS volume.

**SSD volume types** (transactional, low latency). Built for small, random reads and writes, where **IOPS** (input/output operations per second) is the main metric.

| Type | Best for | Characteristics |
| --- | --- | --- |
| **General Purpose SSD (gp3, gp2)**: the default | Boot volumes, dev/test environments, medium-sized databases | Balances price and performance. gp3: up to 80,000 IOPS and 2,000 MiB/s. gp2: up to 16,000 IOPS and 250 MiB/s |
| **Provisioned IOPS SSD (io1, io2, io2 Block Express)**: the heavy option | Mission-critical, I/O-intensive enterprise databases (Oracle, SQL Server, PostgreSQL) | High consistency and sub-millisecond latency. io2 Block Express: up to 256,000 IOPS and 4,000 MiB/s, with 99.999% durability |

**HDD volume types** (throughput, big data). Built for large, sequential access, where **throughput** (MiB/s) is the main metric. HDD volumes **cannot be boot volumes**.

| Type | Best for | Characteristics |
| --- | --- | --- |
| **Throughput Optimized HDD (st1)**: sequential | Big data, data warehouses, log processing | Low cost, for frequently accessed, throughput-heavy workloads. Up to 500 IOPS and 500 MiB/s |
| **Cold HDD (sc1)**: lowest cost | Infrequently accessed data, archives, cold backups | The cheapest HDD option. Up to 250 IOPS and 250 MiB/s |

### AMI (Amazon Machine Image)

Think of it as a **template**. An AMI is a pre-configured software template used to launch a virtual server (an EC2 instance).

### Security groups

The **bouncer at the door**: it looks at traffic and checks whether access is allowed.

- **Allow rules only** (no deny rules)
- **Stateful** (return traffic is allowed automatically)
- A rule can use **another security group as the source**

## Containers and serverless (ECS, EKS, Fargate, Lambda)

### Containers

A container shares the host's operating system, which is why it is fast.

1. **Consistent** from dev to prod (same behavior everywhere)
2. **Fast** to start
3. **Easy to copy**

### Orchestration

If you need more than 500 copies, you can't copy them by hand or fix them one by one when they fail. **Orchestration** decides which container runs where, how many copies run, and restarts failed ones.

| Service | What it is | Analogy |
| --- | --- | --- |
| **ECS** (Elastic Container Service) | AWS's own orchestrator. Simple, plug and play | An automatic car |
| **EKS** (Elastic Kubernetes Service) | Managed Kubernetes. Open source, so no vendor lock-in | A manual car |

### Fargate

A way to run containers **without worrying about servers**. It answers the question "who handles the server?" with "AWS does". It works with both ECS and EKS.

### Lambda and serverless

**Serverless** means servers still exist, they're just not your problem. It's like the electric company: you use the power without running the power plant.

**Lambda** works like this: something calls a function, Lambda runs it, then stops.

- You pay **per request and per run**.
- It has **no memory** between runs (stateless).
- It has a **cold start**: if a function hasn't been called for a long time, the next run takes longer to start.

## Elasticity and scaling

| Concept | Definition | CCP context |
| --- | --- | --- |
| **Elasticity** | The ability to **automatically** add or remove IT resources in real time to match demand, so you only pay for what you use | If a sudden spike in traffic hits your web app, AWS scales resources up automatically. When traffic drops, it shrinks them back down |
| **Load balancing** | Automatically distributing incoming application or network traffic across multiple targets (such as EC2 instances) | **Elastic Load Balancing (ELB)**, such as an Application Load Balancer, is a single entry point that stops any one server from being overwhelmed and handles health checks |
| **Auto Scaling** | An automated feature (such as an **Auto Scaling group, ASG**) that adjusts the number of compute instances up or down based on policies and real-time metrics (such as CPU utilization) | Keeps exactly the right capacity running: launches instances in high demand and terminates them when demand falls |
| **Scale up (vertical)** | Increase the capacity of a **single** server by upgrading its specs (for example, t3.micro to m6i.4xlarge) | Simple architecture, but limited by hardware caps and usually needs a reboot (downtime) |
| **Scale out (horizontal)** | Add **more** instances to the pool instead of making one bigger | The cornerstone of AWS-native architecture. Works with load balancers and ASGs for high availability and fault tolerance |

### Types of load balancer

A load balancer gives out jobs to many servers so none is overloaded. Think of it as a traffic enforcer that receives requests (site visitors) and spreads them across servers.

| Type | Layer | Best for |
| --- | --- | --- |
| **ALB** (Application Load Balancer) | Layer 7 (application) | HTTP/HTTPS and web traffic. Can route by URL path, for example `/images` to one set of servers and `/shop` to another |
| **NLB** (Network Load Balancer) | Layer 4 (transport) | TCP, UDP and TLS. Use it when you need **ultra-low latency** and very high speed (millions of requests per second) |
| **GWLB** (Gateway Load Balancer) | Layer 3 (network) | Traffic inspection. Lets third-party **virtual appliances and firewalls** check data before it enters or leaves the network |

### EC2 Auto Scaling and Auto Scaling groups (ASG)

**EC2 Auto Scaling** adds servers (scale out) or removes them (scale in) depending on demand. When many people visit, it adds servers. When few do, it removes them to save money.

An **ASG** has three capacity settings:

| Setting | Meaning |
| --- | --- |
| **Minimum** | The lowest number of servers that must always be running, even with no visitors |
| **Desired** | The normal or target number of servers you want running |
| **Maximum** | The upper limit AWS may launch, so your bill can't explode if a huge crowd suddenly arrives |

### Scaling policies

| Policy | What it does | How it works | CCP exam tip |
| --- | --- | --- | --- |
| **Target tracking** | Keeps a metric at a target value you choose, like a household thermostat | Pick a metric (for example, average CPU at 60% or ALB request count). AWS adds or removes instances to stay close to the target | The **recommended default** and easiest policy: AWS manages both scale-out and scale-in automatically |
| **Step scaling** | Scales in steps depending on how far a metric breaches a threshold | You create CloudWatch alarms and graduated rules. Example: CPU 70–89% adds **1 instance**, CPU 90% or more adds **3 instances** | Needs a **CloudWatch alarm**. Gives fine-grained control over aggressive vs mild responses |
| **Scheduled scaling** | Scales at a predictable, pre-defined date and time | Instead of reacting to live metrics, you set a calendar. Example: scale out to 10 instances every Friday at 6 PM, scale back at 10 PM | Best for **known traffic patterns**, predictable batch jobs and recurring events (payroll mornings, the 1st of the month) |

### Putting it together

- **Auto Scaling and the load balancer work hand in hand:** the balancer spreads traffic, Auto Scaling changes how many servers exist.
- **ECS and Fargate have their own auto scaling**, but instead of servers they add **containers (tasks)**.
- **How do systems stay online?** Auto Scaling plus elasticity gives you cost savings, high availability and a calm life with no hassle.
