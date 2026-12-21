# 03 · Networking: VPC, Route 53 and Connectivity

How AWS networks are built: your private network (VPC), DNS (Route 53) and ways to connect VPCs and offices.

## 1. Amazon VPC (Virtual Private Cloud)

- Your own **logically isolated** private network inside AWS. Other companies' VPCs can sit in the same data center and still can't see inside yours.
- **Secure by default:** nothing gets in until you open a path on purpose.
- You pick an **IP range (CIDR block)** when you create it, e.g. 10.0.0.0/16 = about 65,536 addresses (the "number of lots" in your subdivision).
- A VPC lives in **one Region** and spans all its Availability Zones.

## 2. VPC building blocks

| Component | Analogy in the video | What it does |
| --- | --- | --- |
| Subnet | A block inside the subdivision | A slice of the VPC's IP range, placed in **one AZ** |
| Public subnet | Houses facing the gate | Has a route to the Internet Gateway. Put load balancers and NAT gateways here |
| Private subnet | Houses at the back, hidden | No route to the internet. Put app servers, databases and secrets here |
| Internet Gateway (IGW) | The subdivision gate | The door between the VPC and the internet. **One per VPC.** No IGW means no internet traffic at all |
| NAT Gateway | The delivery rider | Lets private-subnet servers go **out** (updates, payment APIs) while blocking connections **in**. Outbound only. Lives in a public subnet |
| Route table | The roads and directions | Rules that say where traffic goes: 10.0.0.0/16 → local, 0.0.0.0/0 → igw-… |
| Security group | The guard at each house's door | Firewall at the **instance** level. Decides who can get in and on which port. **Default: all inbound denied** |

**Key rule (exam and interview favourite):** a subnet is public or private because of its **route table**, not its name. A route to the Internet Gateway makes it public. No such route means it's private.

## 3. Classic VPC design (draw this from memory)

- Internet Gateway on the edge of the VPC.
- **Public subnets:** load balancer and NAT gateway.
- **Private subnets:** app servers and database.
- Everything is duplicated across **2 Availability Zones**, so if one AZ fails the other keeps running (high availability).

## 4. Case study: Nena's Bakery (3-tier design and defense in depth)

At first the bakery only had a menu site, which was fine to make fully public. After adding online ordering (names, addresses, payment details) and an admin dashboard, the data had to be locked down:

1. **Layer 1, public subnet:** load balancer only. It's the shop front: it handles traffic but holds no data.
2. **Layer 2, private subnet:** app servers (the ordering system, "the kitchen"). No public IP. Its security group only accepts traffic from the load balancer.
3. **Layer 3, innermost private subnet:** database. Its security group only accepts the app server, on one port.

- **Defense in depth:** several walls one after another, not just one. An attacker who gets past the load balancer still faces two more walls before the card data.
- **NAT gateway** lets the app servers call the payment gateway outbound without being reachable from outside.
- Summary: one design, three layers, two controlled directions of traffic.

## 5. Amazon Route 53 (DNS)

- The **phone book of the internet:** you look up a name (nenasbakery.ph) and get back a number (an IP address).
- **Request flow:** browser → asks Route 53 → gets the load balancer's IP → goes through the Internet Gateway → reaches the load balancer in the VPC. This takes milliseconds.
- **Record types:**
  - **A:** name → IPv4 address (the most basic one)
  - **CNAME:** name → another name ("ask that one instead")
  - **Alias:** AWS-specific. Points directly at AWS resources (ELB, S3, CloudFront) with no hard-coded IP
  - **MX:** sends email to the right mail server
- **Smart routing:**
  - **Latency-based routing:** sends each user to the fastest Region, e.g. Asia → Singapore, Europe → Frankfurt
  - **Health checks / failover:** if a server goes down, traffic shifts automatically to a healthy one
- **Trivia:** it's called "53" because DNS uses **port 53**.

## 6. Connectivity options (4 to know)

| Option | Analogy | Use when | Catch |
| --- | --- | --- | --- |
| VPC Peering | A private door between two subdivisions | 2–3 VPCs need to talk privately and directly | One-to-one and **not transitive**: A↔B plus B↔C does not give A↔C. Turns into a "spaghetti network" at scale (6 VPCs = 15 connections) |
| Transit Gateway | An airport hub | Many VPCs, and the number keeps growing. Can also attach on-prem/office networks | Hub-and-spoke: one connection per VPC |
| Site-to-Site VPN | An armored van on a public highway | Office ↔ AWS, needed quickly and on a low budget | **Encrypted but over the public internet**, so speed can vary. Fast and cheap to set up |
| AWS Direct Connect | A private tunnel only you use | Office or data center ↔ AWS when performance must be consistent (banks, hospitals, large enterprises) | **Dedicated physical line**, not the internet. Low latency and consistent speed, but expensive and takes **weeks to months** to install |

**Cheat sheet:**

- 2–3 VPCs → **Peering**
- Many VPCs, still growing → **Transit Gateway**
- Office → AWS, fast setup, cheap → **VPN**
- Office → AWS, critical, consistent performance → **Direct Connect**

## 7. Troubleshooting mindset

- App can't reach the database → check the **security group**.
- Website can't be reached → check the **route table** or **DNS**.
- **Homework from the video:** draw the VPC diagram from memory with paper and pen, then explain out loud why the database is private.

## CCP exam tips and common traps

Some of these points aren't in the video, but they show up next to these topics on the CCP exam.

- **Security group vs Network ACL (NACL):** the video only covers security groups. Security groups work at the **instance** level, are **stateful** (return traffic is allowed automatically) and have **allow rules only**. NACLs work at the **subnet** level, are **stateless** and support both **allow and deny** rules. If a question asks how to block a specific IP address, the answer is a NACL.
- **NAT Gateway vs Internet Gateway:** if private instances need to download patches but must not be reachable from the internet, the answer is a **NAT Gateway**, not an IGW.
- **VPN vs Direct Connect:** keywords like *encrypted, over the internet, quick, low cost* point to **Site-to-Site VPN**. Keywords like *dedicated, private connection, consistent, not over the internet* point to **Direct Connect**. Direct Connect is not encrypted by default; people often run a VPN over it for that.
- **Peering vs Transit Gateway:** *simplify connecting many VPCs and on-prem networks, hub-and-spoke* points to **Transit Gateway**.
- **Route 53 routing policies to recognise:** Simple, Weighted (split traffic by %), Latency-based, Failover (with health checks), Geolocation (by user's location). Route 53 is also a **domain registrar**.
- **Other VPC services you might see:** **VPC endpoints** (reach S3, DynamoDB and other AWS services privately without the internet), **AWS PrivateLink**, **VPC Flow Logs** (capture IP traffic info for troubleshooting).
- **Shared responsibility:** configuring security groups, NACLs and route tables is **your** job (the customer's), not AWS's.
