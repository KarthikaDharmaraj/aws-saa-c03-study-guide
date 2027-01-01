# Week 3: Compute, load balancing and scaling

[← Back to the study guide](../README.md)

This week covers how applications run on AWS and how they stay available when servers fail or traffic grows. EC2, load balancers and Auto Scaling appear in almost every "design resilient" and "design cost-optimized" exam question.

## Goals and study plan

By the end of week 3 you can build a load-balanced, self-healing web application that scales on its own, and pick the right instance, storage and purchase option for a workload.

**Week 3 goals:**

- Read an instance type name and pick the right instance family.
- Choose between On-Demand, Savings Plans, Reserved Instances, Spot and Dedicated options.
- Choose the right EBS volume type, and explain snapshots and instance store.
- Choose between ALB, NLB and Gateway Load Balancer.
- Explain how an Auto Scaling group replaces failed instances and scales with load.
- Know when Lambda, containers (ECS, EKS, Fargate) or Elastic Beanstalk fit better than EC2.

### Study block 1 (about 90 min): EC2 and storage

1. **Recall, 10 min:** write down 5 things from week 2 (networking) from memory.
2. **Concept, 35 min:** instance types, purchase options, placement groups, EBS and instance store (notes below).
3. **Lab 1, 40 min:** add an EBS volume to an instance, use it, snapshot it, restore it in another AZ.
4. **Wrap-up, 5 min:** explain out loud why an EBS volume can't move to another AZ directly.

### Study block 2 (about 120 min): Load balancing and Auto Scaling

1. **Recall quiz, 10 min:** the 5 quiz questions below, no notes.
2. **Concept, 30 min:** load balancers and Auto Scaling.
3. **Lab 2, 80 min:** launch template, Application Load Balancer, Auto Scaling group; then kill an instance and load the CPU to watch it heal and scale.

### Study block 3 (about 60 min): Serverless and containers overview

1. **Concept, 30 min:** Lambda, ECS, EKS, Fargate, Elastic Beanstalk.
2. **Practice questions, 30 min:** the 10 questions below. For each one, write why every wrong option is wrong.

## The target architecture

This is what you build in Lab 2.

```mermaid
flowchart TB
    U((Users)) -- "HTTP 80" --> ALB["Application Load Balancer<br/>lab-alb · alb-sg"]
    subgraph VPC["Default VPC · eu-central-1"]
        ALB --> TG["Target group lab-tg<br/>health check: GET /"]
        subgraph ASG["Auto Scaling group lab-asg · min 2 · desired 2 · max 4"]
            subgraph AZa["AZ eu-central-1a"]
                I1["EC2 web server"]
            end
            subgraph AZb["AZ eu-central-1b"]
                I2["EC2 web server"]
            end
        end
        TG --> I1
        TG --> I2
    end
    LT["Launch template lab-web-lt<br/>AMI · type · user data · web-asg-sg"] -. "used to launch" .-> ASG
    CW["CloudWatch: average CPU > 50%"] -. "scale out / in" .-> ASG
```

## EC2 instances

EC2 (Elastic Compute Cloud) gives you virtual servers, called instances, billed by the second.

### Reading an instance type name

`m7g.xlarge` means:

| Part | Meaning |
| --- | --- |
| `m` | **Family:** what the instance is optimised for |
| `7` | **Generation:** higher is newer, and usually better value |
| `g` | **Extra attribute:** `g` = AWS Graviton (ARM) processor, `i` = Intel, `a` = AMD, `d` = local NVMe disk, `n` = extra network speed |
| `xlarge` | **Size:** nano, micro, small, medium, large, xlarge, 2xlarge… Each step roughly doubles CPU and memory |

| Family | Optimised for | Typical use |
| --- | --- | --- |
| **t** (t3, t4g) | General purpose, **burstable** | Small web servers, dev/test. Earns CPU credits while idle and spends them in bursts |
| **m** (m7i, m7g) | General purpose, balanced | Application servers, most business apps |
| **c** (c7i, c7g) | **Compute** | Batch processing, video encoding, gaming servers, high-traffic web |
| **r, x** (r7i, x2) | **Memory** | In-memory caches, large databases, real-time analytics |
| **i, d** (i4i, d3) | **Storage** (fast local disks) | NoSQL databases, data warehousing |
| **p, g, inf, trn** | **Accelerated** (GPU or AWS ML chips) | Machine learning, graphics |

**Graviton** (ARM) instances usually give around 20% better price-performance than the same x86 size, if the software runs on ARM.

### Purchase options

| Option | Discount vs On-Demand | Commitment | Best for |
| --- | --- | --- | --- |
| **On-Demand** | None | None; pay per second | Short, unpredictable workloads; testing |
| **Savings Plans** | Up to ~72% | A fixed $/hour spend for 1 or 3 years | Steady usage. **Compute Savings Plans** cover any instance family, Region, Fargate and Lambda; **EC2 Instance Savings Plans** give more discount but are tied to one family in one Region |
| **Reserved Instances** | Up to ~72% | A specific instance type in a Region for 1 or 3 years | Steady usage; older model, mostly replaced by Savings Plans. **Convertible** RIs can be exchanged for other types |
| **Spot Instances** | Up to ~90% | None, but AWS can take the instance back with a **2-minute warning** | Interruptible work: batch jobs, CI builds, data processing, stateless web servers in a mixed group |
| **Dedicated Instances** | Costs more | — | Hardware not shared with other customers |
| **Dedicated Hosts** | Costs more | — | A whole physical server you control; needed for **per-socket or per-core software licences** (some Windows Server, SQL Server, Oracle licences) |
| **Capacity Reservations** | None | Reserve capacity in one AZ | Guarantee capacity for a big event; can be combined with Savings Plans for discount |

**Exam patterns:**

- "Steady workload running 24/7 for years, flexible instance type" → **Compute Savings Plan**.
- "Batch job that can be interrupted and restarted, lowest cost" → **Spot**.
- "Existing server-bound software licences (bring your own licence)" → **Dedicated Hosts**.
- "Must not share hardware with other customers" (no licence requirement) → **Dedicated Instances**.

### Placement groups

| Type | How instances are placed | Use |
| --- | --- | --- |
| **Cluster** | Close together in **one AZ** | Lowest latency and highest throughput between instances: HPC, tightly coupled jobs. Risk: one AZ |
| **Spread** | Each on **different hardware**, max **7 per AZ** per group | A small number of critical instances that must not fail together |
| **Partition** | Groups of instances on separate racks (partitions), up to 7 per AZ | Large distributed systems like Hadoop, Cassandra, Kafka |

### AMIs and user data

- An **AMI** (Amazon Machine Image) is the template for an instance: the operating system plus any installed software. AMIs are **regional**; to use one in another Region, **copy** it there.
- **User data** is a script that runs as root on the **first boot**. You used it in Week 2 to install Apache.
- The **Instance Metadata Service** (IMDS, at 169.254.169.254) lets an instance read facts about itself: its ID, AZ and role credentials. Use **IMDSv2**, which requires a token.

**In companies:** teams build their own "golden AMIs" with the OS hardened and software pre-installed (using EC2 Image Builder or Packer), so new instances boot ready in seconds. Graviton and Spot are widely used to cut costs, and Compute Savings Plans cover the steady baseline.

## EC2 storage: EBS and instance store

### EBS (Elastic Block Store)

An EBS volume is a network-attached virtual disk for one EC2 instance.

- An EBS volume lives in **one AZ** and can only attach to instances in **that same AZ**.
- It survives instance stops and terminations (unless "delete on termination" is on, which is the default for the root volume).
- You can grow a volume or change its type while it's in use.
- Encryption with KMS is simple to turn on, and it's recommended as the default for every account.

| Type | Kind | Performance | Use |
| --- | --- | --- | --- |
| **gp3** | SSD, general purpose | 3,000 IOPS and 125 MB/s included, adjustable independently of size | **Default choice**: boot volumes, most applications |
| gp2 | SSD, general purpose (older) | IOPS grows with size | Older setups; gp3 is cheaper and more flexible |
| **io2 Block Express** | SSD, provisioned IOPS | Up to 256,000 IOPS, sub-millisecond latency | Critical databases needing very high, consistent IOPS. Supports **Multi-Attach** |
| **st1** | HDD, throughput optimised | High MB/s, low IOPS | Big sequential reads: logs, data warehouses, big data. **Can't be a boot volume** |
| **sc1** | HDD, cold | Lowest cost | Rarely accessed data. **Can't be a boot volume** |

**Snapshots:**

- A snapshot is a point-in-time backup of a volume, stored in S3 (managed by AWS, not visible as a bucket).
- Snapshots are **incremental**: only changed blocks are stored after the first one.
- Snapshots are **regional**, so you can create a new volume from a snapshot **in any AZ** of the Region. This is how you "move" a volume to another AZ. To move to another Region, **copy** the snapshot.
- **Data Lifecycle Manager** or **AWS Backup** schedules snapshots automatically.
- **Recycle Bin** can protect deleted snapshots for a set time.

### Instance store

- Physical disks attached directly to the host server. Very fast.
- **Temporary:** data is lost when the instance stops, is terminated, or the hardware fails. It survives a reboot.
- Use it for caches, buffers, scratch data, or data copied across several instances.

**Exam patterns:**

- "Highest IOPS, data can be lost, or is replicated elsewhere" → **instance store**.
- "Database needs 100,000 consistent IOPS" → **io2**.
- "Move an EBS volume to another AZ" → **snapshot, then create a volume from it in the new AZ**.
- "Cheapest storage for large, sequential, infrequently read data on EC2" → **sc1** (or st1 if frequent).

**In companies:** gp3 is the default everywhere, EBS encryption by default is switched on for every account, and snapshots are managed by AWS Backup policies rather than by hand.

## Load balancers

Elastic Load Balancing spreads incoming traffic across healthy targets in several AZs, and stops sending traffic to targets that fail health checks.

| | Application Load Balancer (ALB) | Network Load Balancer (NLB) | Gateway Load Balancer (GWLB) |
| --- | --- | --- | --- |
| Layer | 7 (HTTP, HTTPS, gRPC) | 4 (TCP, UDP, TLS) | 3 (IP packets) |
| Routing | By **path** (`/api`), **host** (`api.example.com`), headers, query string | By port | Sends all traffic through appliances |
| Performance | Very high | **Extreme**: millions of requests per second, very low latency | — |
| Static IP | No (use a DNS name) | **Yes**, one per AZ; can use Elastic IPs | — |
| Targets | Instances, IPs, **Lambda functions**, containers | Instances, IPs, an ALB | Firewall / inspection appliances |
| Typical use | Web apps, microservices, containers | Gaming, IoT, non-HTTP protocols, when clients need fixed IPs | Third-party firewalls and intrusion detection |

**Features to know:**

- **Target group:** the set of targets a load balancer sends traffic to, with its **health check** (for example "GET / must return 200").
- **Listener:** the port and protocol the load balancer listens on (for example HTTPS 443), with rules for where to send traffic.
- **TLS/SSL termination:** the load balancer handles HTTPS with a certificate from **AWS Certificate Manager** (free); **SNI** lets one ALB serve several domains with different certificates.
- **Sticky sessions:** send one user to the same target every time (uses a cookie). Better: store sessions in ElastiCache or DynamoDB so any server can answer.
- **Cross-zone load balancing:** spread traffic evenly across all targets in all AZs. On by default for ALB; off by default for NLB.
- **Deregistration delay** (connection draining): when a target is removed, let its open requests finish first (default 300 seconds).
- The client's real IP reaches targets behind an ALB in the **X-Forwarded-For** header.

**Exam patterns:**

- "Route `/images` to one group of servers and `/api` to another" → **ALB** path-based routing.
- "Clients need static IP addresses to whitelist" → **NLB** (or Global Accelerator in front of an ALB).
- "Inspect all traffic with third-party firewall appliances" → **Gateway Load Balancer**.

**In companies:** the ALB is the standard front door for web apps and containers, with HTTPS only (HTTP redirected to HTTPS), a certificate from ACM, and **AWS WAF** attached. Servers sit in private subnets and only accept traffic from the ALB's security group.

## Auto Scaling

An **Auto Scaling group (ASG)** keeps the right number of healthy EC2 instances running, across several AZs.

**Building blocks:**

- **Launch template:** what to launch (AMI, instance type, security groups, user data, IAM role). Launch templates replaced the older "launch configurations".
- **Capacity:** **minimum**, **desired** and **maximum** number of instances. The ASG never goes below min or above max.
- **Health checks:** **EC2** checks (is the instance running?) by default. Turn on **ELB** health checks so an instance whose web server has crashed is also replaced.
- **Self-healing:** an unhealthy or terminated instance is replaced automatically.
- **AZ balancing:** the ASG spreads instances evenly across its AZs, and rebalances if one AZ has more.

**Scaling policies:**

| Policy | How it works | Example |
| --- | --- | --- |
| **Target tracking** | Keep a metric at a target value, like a thermostat | Keep average CPU at 50%. **Simplest and most common** |
| **Step scaling** | Add or remove different amounts depending on how far a CloudWatch alarm is breached | CPU > 60%: add 1; CPU > 80%: add 3 |
| **Simple scaling** | One alarm, one action, then a cooldown | Older; step scaling is better |
| **Scheduled** | Change capacity at set times | Scale to 10 every weekday at 08:00 |
| **Predictive** | Uses machine learning on past traffic to scale **before** a regular daily or weekly peak | Morning traffic rush every day |

**More terms:**

- **Cooldown / instance warm-up:** a waiting time after scaling so new instances can start before the ASG reacts again.
- **Lifecycle hooks:** pause an instance while it launches or terminates, to run a script (for example install software, or copy logs before it's gone).
- **Termination policy (default):** pick the AZ with the most instances, then the instance with the oldest launch template, then the one closest to the next billing hour.
- **Mixed instances policy:** one ASG using several instance types and a mix of On-Demand and Spot.
- **Good metrics for web apps:** CPU utilisation, or **ALB request count per target**.

**Exam patterns:**

- "Automatically replace instances that fail, in several AZs" → **ASG** with ELB health checks, min capacity ≥ 2 across 2+ AZs.
- "Traffic rises every day at 9:00 and servers are slow for the first minutes" → **scheduled** or **predictive** scaling.
- "Instances are replaced even though they're fine" or "aren't replaced when the app crashes" → check the **health check type** and **grace period**.

**In companies:** almost every EC2-based application runs in an ASG, even with a fixed size, just for self-healing. Updates are rolled out with **instance refresh** (replacing instances gradually with a new launch template version), and the ASG, launch template and load balancer are all defined in Terraform or CloudFormation.

## Serverless and containers: when not to manage servers

| Service | What it is | Key facts | When to pick it |
| --- | --- | --- | --- |
| **Lambda** | Runs your code in response to events; no servers | Max **15 minutes** per run; 128 MB to **10 GB** memory (CPU grows with memory); pay per request and per millisecond; triggers from API Gateway, S3, SQS, EventBridge and more | Short, event-driven tasks; unpredictable traffic; "least operational overhead" |
| **ECS** | AWS's container orchestration service | Runs Docker containers as **tasks** and **services** | Containers, AWS-native and simpler than Kubernetes |
| **EKS** | Managed **Kubernetes** | Same Kubernetes as elsewhere | Teams already using Kubernetes, or needing portability |
| **Fargate** | Serverless compute **for ECS and EKS** | No EC2 instances to manage; pay per task vCPU and memory | Containers without managing servers |
| **ECR** | Container image registry | Stores Docker images privately | Used with ECS, EKS, Lambda container images |
| **Elastic Beanstalk** | Upload your code; AWS creates EC2, ASG and load balancer for you | You still have access to the resources underneath | Quickly deploy a standard web app without designing the infrastructure |
| **AWS Batch** | Runs batch jobs at any scale on EC2 or Fargate, with Spot | Queues and schedules jobs | Long-running batch processing (over 15 minutes, so not Lambda) |
| **Lightsail** | Simple virtual servers at a fixed monthly price | Limited features | Small websites, beginners; rarely the exam answer for businesses |

**Exam patterns:**

- "Run containers without managing servers" → **Fargate**.
- "Processing takes 40 minutes" → **not Lambda** (15-minute limit); use ECS/Fargate, Batch or EC2.
- "Migrate existing Kubernetes workloads" → **EKS**.
- "Developers want to deploy a web app without managing infrastructure, quickly" → **Elastic Beanstalk**.

**In companies:** new applications are mostly built on containers (ECS or EKS, often with Fargate) or Lambda, not directly on EC2. EC2 with Auto Scaling remains common for existing applications, software with special licensing, and workloads needing specific hardware.

## Lab 1: EBS volume, snapshot and restore in another AZ (40 min)

You add a second disk to an instance, put a file on it, snapshot it, and restore it in another AZ, proving that volumes are tied to an AZ while snapshots aren't. Everything here is within the free tier if you delete it the same day.

**Before starting:** sign in as your admin user, Region **Europe (Frankfurt) eu-central-1**. This lab uses the **default VPC**, which has a public subnet in every AZ. Console labels change occasionally; if a button has a slightly different name, look for the nearest match.

### Step 1: Launch an instance

1. **EC2 → Instances → Launch instances**. Name: `ebs-lab`.
2. AMI: **Amazon Linux 2023**. Instance type: the one marked **Free tier eligible**. Key pair: **Proceed without a key pair**.
3. **Network settings → Edit**: VPC: the **default VPC**. Subnet: the one in **eu-central-1a**. Auto-assign public IP: **Enable**.
4. Firewall: **Create security group**, name `ebs-lab-sg`, keep **Allow SSH traffic from Anywhere**. This lets the browser-based EC2 Instance Connect reach it; it's acceptable only for a short lab.
5. **Launch instance**. Wait for **3/3 checks passed**.

### Step 2: Create and attach a volume

1. **EC2 → Elastic Block Store → Volumes → Create volume**.
2. Volume type: **gp3**. Size: `2` GiB. **Availability Zone: eu-central-1a** (the same AZ as the instance; it won't attach otherwise).
3. Tag: Name = `lab-data`. **Create volume**. Wait until its state is **Available**.
4. Select `lab-data`, **Actions → Attach volume**. Instance: `ebs-lab`. Device name: keep the suggested one (for example `/dev/sdf`). **Attach volume**.

### Step 3: Format, mount and use the disk

Connect: select `ebs-lab`, **Connect → EC2 Instance Connect → Connect using a Public IP → Connect**.

```bash
lsblk
```

`lsblk` lists the block devices (disks) the server sees. You'll see `nvme0n1` (the root disk, with its partitions) and a new `nvme1n1` of 2G with nothing under it. On modern instances, EBS volumes appear as NVMe devices, so the name differs from the `/dev/sdf` you picked in the console.

```bash
sudo file -s /dev/nvme1n1
```

- `sudo` runs the command as the administrator (root).
- `file -s` looks at what's on the device. **Expected:** `/dev/nvme1n1: data`, which means it's empty, with no file system yet. Only format a disk that says `data`; formatting erases everything on it.

```bash
sudo mkfs -t xfs /dev/nvme1n1
```

`mkfs` (make file system) formats the disk. `-t xfs` picks XFS, the default file system on Amazon Linux.

```bash
sudo mkdir /data
sudo mount /dev/nvme1n1 /data
df -h /data
```

- `mkdir /data` creates an empty folder to use as the disk's entry point.
- `mount` connects the disk to that folder. Everything saved under `/data` now goes onto the EBS volume.
- `df -h /data` shows the disk's size and free space, `-h` meaning human-readable (G and M instead of bytes). **Expected:** about 2.0G.

```bash
echo "Saved on EBS in eu-central-1a" | sudo tee /data/proof.txt
cat /data/proof.txt
```

- `echo "..."` prints the text; the `|` passes it to the next command.
- `sudo tee /data/proof.txt` writes it into a file (as root, because `/data` belongs to root).
- `cat` prints the file, to check it was saved.

### Step 4: Snapshot the volume

1. **EC2 → Volumes**, select `lab-data`, **Actions → Create snapshot**.
2. Description: `lab-data snapshot`. **Create snapshot**.
3. **EC2 → Snapshots**. Wait until the status is **Completed** (about a minute for a small, nearly empty volume).

Note the snapshot has **no Availability Zone**, only a Region. That's the key difference from the volume.

### Step 5: Restore the snapshot in another AZ

1. Select the snapshot, **Actions → Create volume from snapshot**.
2. Volume type **gp3**, size `2`. **Availability Zone: eu-central-1b**. Tag Name = `lab-data-copy`. **Create volume**.
3. Try attaching `lab-data-copy` to `ebs-lab`: **Actions → Attach volume**. The instance **doesn't appear in the list**, because `ebs-lab` is in eu-central-1a and the new volume is in eu-central-1b.

That's the lesson: **volumes are locked to their AZ; snapshots let you recreate a volume in any AZ**. To use the copy, you'd launch an instance in eu-central-1b and attach it there, and the file `proof.txt` would be on it.

### Step 6: Clean up

1. In the terminal: `sudo umount /data` (disconnects the disk safely; note the spelling, `umount`).
2. **Volumes:** select `lab-data`, **Actions → Detach volume**. When it's **Available**, **Actions → Delete volume**. Delete `lab-data-copy` too.
3. **Snapshots:** select the snapshot, **Actions → Delete snapshot**.
4. **Instances:** terminate `ebs-lab`. Its root volume is deleted with it.
5. **Security Groups:** delete `ebs-lab-sg` once the instance is terminated.

### What companies do instead

- Extra disks are defined in the launch template or Terraform and mounted automatically at boot, with an entry in `/etc/fstab` (the file that tells Linux which disks to mount on every start).
- Snapshots are scheduled by **AWS Backup** with retention rules, and often copied to another Region or account for disaster recovery.
- **EBS encryption by default** is turned on for the whole account, so no one can create an unencrypted volume by mistake.
- Shared file storage for many servers uses **EFS** or **FSx**, not EBS (Week 4).

## Lab 2: Load-balanced, self-healing, auto-scaling web app (80 min)

You build the architecture from the diagram: a launch template, an Application Load Balancer, and an Auto Scaling group across 2 AZs. Then you terminate an instance to watch it heal, and load the CPU to watch it scale out.

**Cost note:** the load balancer is billed **by the hour** (a few cents per hour in Frankfurt), and extra instances launched by scaling may go beyond the free tier hours. Finish the lab and clean up in the same session. The zero-spend budget alert will email you if anything is charged.

This lab uses the **default VPC** to keep it focused on compute. In real projects, the instances would sit in private subnets (see "What companies do instead").

### Step 1: Security groups

**1a. For the load balancer:**

1. **EC2 → Security Groups → Create security group**.
2. Name: `alb-sg`. Description: `HTTP from the internet`. VPC: the **default VPC**.
3. Inbound rule: Type **HTTP**, Source **Anywhere-IPv4**. **Create security group**.

**1b. For the web servers:**

1. **Create security group**. Name: `web-asg-sg`. Description: `HTTP from the ALB, SSH for the lab`. VPC: default VPC.
2. Inbound rule 1: Type **HTTP**, Source **Custom**, then start typing `alb-sg` and select it from the list.
3. Inbound rule 2: Type **SSH**, Source **Anywhere-IPv4** (only so you can connect with EC2 Instance Connect for the CPU test).
4. **Create security group**.

Why rule 1 references `alb-sg` instead of an IP range: the web servers accept web traffic **only from the load balancer**, whatever IP addresses it or the servers get. Opening the public IP of a server directly in a browser won't work, which is the point.

### Step 2: Launch template

1. **EC2 → Instances → Launch Templates → Create launch template**.
2. Name: `lab-web-lt`. Description: `Week 3 web server`. Tick **Provide guidance to help me set up a template that I can use with EC2 Auto Scaling**.
3. **Application and OS Images:** **Amazon Linux 2023**.
4. **Instance type:** the Free tier eligible type (for example t3.micro).
5. **Key pair:** **Don't include in launch template**.
6. **Network settings:** Subnet: **Don't include in launch template** (the ASG picks the subnets). Security groups: **Select existing security group**, `web-asg-sg`.
7. Expand **Advanced details**. Scroll to **User data** and paste:

```bash
#!/bin/bash
dnf install -y httpd
TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
ID=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id)
AZ=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/placement/availability-zone)
echo "<h1>Hello from $ID in $AZ</h1>" > /var/www/html/index.html
systemctl enable --now httpd
```

What each line does:

- `#!/bin/bash`: run the script with the bash shell.
- `dnf install -y httpd`: install the Apache web server.
- `TOKEN=$(curl ... -X PUT .../api/token ...)`: get an IMDSv2 session token, valid 300 seconds, and store it in the variable `TOKEN`. You did the same in Week 1's Lab 2.
- `ID=$(curl ... meta-data/instance-id)`: ask the metadata service for this instance's ID (like `i-0abc...`) and store it in `ID`.
- `AZ=$(curl ... placement/availability-zone)`: ask which AZ the instance runs in and store it in `AZ`.
- `echo "<h1>Hello from $ID in $AZ</h1>" > .../index.html`: write a web page showing both, so you can see **which server answered**.
- `systemctl enable --now httpd`: start Apache now and on every reboot.

8. **Create launch template**.

### Step 3: Target group

1. **EC2 → Load Balancing → Target Groups → Create target group**.
2. Target type: **Instances**. Name: `lab-tg`. Protocol **HTTP**, port **80**. VPC: default VPC.
3. **Health checks:** protocol HTTP, path `/`. Expand **Advanced health check settings**: set **Healthy threshold** to `2` and **Interval** to `10` seconds, so new servers count as healthy faster in the lab.
4. **Next**. Don't register any targets; the Auto Scaling group will do that. **Create target group**.

What the health check means: every 10 seconds, the load balancer requests `/` from each server. Two successful answers in a row (HTTP 200) mark it **healthy**; failed checks mark it **unhealthy** and it stops receiving traffic.

### Step 4: Application Load Balancer

1. **EC2 → Load Balancers → Create load balancer → Application Load Balancer → Create**.
2. Name: `lab-alb`. Scheme: **Internet-facing**. IP address type: **IPv4**.
3. **Network mapping:** VPC: default VPC. Tick **eu-central-1a** and **eu-central-1b** (the default public subnet in each).
4. **Security groups:** remove the default group, select `alb-sg`.
5. **Listeners and routing:** Listener **HTTP : 80**, Default action: **Forward to** `lab-tg`.
6. **Create load balancer**. The state shows *Provisioning* for a few minutes, then **Active**.

An ALB needs **at least two AZs**. It places its own nodes in each, so it stays up if one AZ fails.

### Step 5: Auto Scaling group

1. **EC2 → Auto Scaling → Auto Scaling Groups → Create Auto Scaling group**.
2. Name: `lab-asg`. Launch template: `lab-web-lt`, version **Latest**. **Next**.
3. **Network:** VPC: default VPC. Availability Zones and subnets: select the default subnets in **eu-central-1a** and **eu-central-1b**. **Next**.
4. **Load balancing:** **Attach to an existing load balancer**, **Choose from your load balancer target groups**, select `lab-tg`.
5. **Health checks:** tick **Turn on Elastic Load Balancing health checks**. Health check grace period: `60` seconds. **Next**.
6. **Group size:** Desired `2`, Min `2`, Max `4`.
7. **Scaling:** **Target tracking scaling policy**. Metric type: **Average CPU utilization**. Target value: `50`. Instance warm-up: `60` seconds. **Next**.
8. Skip notifications and tags (**Next**, **Next**), review, **Create Auto Scaling group**.

What you configured:

- The ASG launches 2 instances from the template, one per AZ, and registers them in `lab-tg`.
- **ELB health checks** mean an instance whose web server stops answering is replaced, not only one that crashes completely.
- The **grace period** gives a new instance 60 seconds to boot and install Apache before health checks count.
- **Target tracking at 50% CPU** adds instances (up to 4) when the average CPU goes above 50%, and removes them when it drops.

### Step 6: Test the load balancer

1. **Target Groups → lab-tg → Targets** tab. Wait until both instances show **healthy** (2 to 4 minutes).
2. **Load Balancers → lab-alb**, copy the **DNS name** (like `lab-alb-123456789.eu-central-1.elb.amazonaws.com`).
3. Open `http://<that DNS name>` in a browser. **Expected:** "Hello from i-... in eu-central-1a" (or 1b).
4. Reload several times with **Ctrl + F5**. The instance ID and AZ **alternate**: the ALB spreads requests across both servers.

### Step 7: Self-healing: terminate an instance

1. **EC2 → Instances**, select **one** of the two instances launched by `lab-asg`, **Instance state → Terminate (delete) instance**, confirm.
2. Keep reloading the web page. It **keeps working**: the ALB only sends traffic to the healthy instance left.
3. **Auto Scaling Groups → lab-asg → Activity** tab. Within a minute or two you see "Terminating EC2 instance..." followed by "Launching a new EC2 instance...", because the group's desired capacity is 2.
4. After a few minutes, the new instance is **healthy** in `lab-tg`, and the page alternates between two instances again, one of them with a new ID.

That's self-healing: nobody had to do anything.

### Step 8: Scale out: load the CPU

1. **EC2 → Instances**, select one running `lab-asg` instance, **Connect → EC2 Instance Connect → Connect using a Public IP → Connect**.
2. Install a load-testing tool and run it:

```bash
sudo dnf install -y stress-ng
stress-ng --cpu 0 --timeout 600
```

- `stress-ng` is a tool that deliberately loads a server.
- `--cpu 0` starts one busy worker on **every** CPU core (0 means "all of them").
- `--timeout 600` stops it automatically after 600 seconds (10 minutes).

3. Connect to the **second** instance the same way and run the same two commands. Target tracking uses the **average** CPU of the group, so both must be busy to push the average above 50%.
4. **Auto Scaling Groups → lab-asg → Monitoring** tab, and the **Activity** tab. After about 3 to 5 minutes, the CloudWatch alarm triggers and the activity shows new instances launching, up to the maximum of 4.
5. Reload the web page: new instance IDs appear.
6. When `stress-ng` stops after 10 minutes (or press **Ctrl + C**), the CPU drops. After about 15 minutes of low CPU, the ASG scales back in to 2. Scaling in is deliberately slower than scaling out, to avoid removing servers too early.

You don't have to wait for the scale-in; you can go straight to the cleanup.

### Step 9: Clean up (in this order)

1. **Auto Scaling Groups:** select `lab-asg`, **Actions → Delete**, type `delete`. This **terminates all its instances**. Deleting the instances alone wouldn't work: the ASG would launch new ones.
2. **Load Balancers:** select `lab-alb`, **Actions → Delete load balancer**, confirm.
3. **Target Groups:** delete `lab-tg`.
4. **Launch Templates:** delete `lab-web-lt`.
5. **Security Groups:** once all instances are terminated, delete `web-asg-sg`, then `alb-sg`. (`web-asg-sg` references `alb-sg`, so it has to go first.)
6. Next day: check **Billing → Bills** and that no budget alert arrived.

### What companies do instead

- Instances run in **private subnets**; only the ALB is in public subnets. Nobody connects with SSH; Session Manager is used when someone needs a shell.
- The ALB listens on **HTTPS 443** with an ACM certificate, redirects HTTP to HTTPS, and has **WAF** attached.
- The AMI is pre-built with the software already installed, so a new instance is ready in seconds instead of installing Apache at boot.
- New versions are rolled out with **instance refresh** or blue/green deployments, and scaling is tested with proper load-testing tools against the ALB, not by stressing individual servers.
- Everything in this lab is a few dozen lines of Terraform, reused for every environment.

## Recall quiz and practice questions

### Recall quiz (no notes)

1. What does the `g` in `m7g.large` mean? *(AWS Graviton, an ARM processor.)*
2. Can an EBS volume be attached to an instance in another AZ? *(No. Snapshot it and create a new volume in the other AZ.)*
3. What happens to instance store data when the instance stops? *(It's lost.)*
4. Which load balancer supports path-based routing? *(Application Load Balancer.)*
5. Which scaling policy works like a thermostat? *(Target tracking.)*

### 10 practice questions (exam style)

Answer all 10 first, then check the answers.

**1.** A company runs a steady workload 24/7 and expects to keep it for 3 years, but may change instance families and move some of it to Fargate. Which option gives the biggest discount with that flexibility?

- A. On-Demand Instances
- B. EC2 Instance Savings Plan
- C. Compute Savings Plan
- D. Spot Instances

**2.** A video rendering job runs every night, takes 3 hours, can be stopped and restarted from checkpoints, and must cost as little as possible. What should be used?

- A. On-Demand Instances
- B. Spot Instances
- C. Dedicated Hosts
- D. Reserved Instances

**3.** A company wants to use its existing per-core Microsoft SQL Server licences on AWS. What should it use?

- A. Dedicated Instances
- B. Dedicated Hosts
- C. Spot Instances
- D. A cluster placement group

**4.** An HPC application needs the lowest possible network latency between its instances. Which placement group should be used?

- A. Spread
- B. Partition
- C. Cluster
- D. No placement group; use several AZs

**5.** A web application must route `/api/*` requests to one group of servers and all other requests to another group. Which load balancer should be used?

- A. Network Load Balancer
- B. Application Load Balancer
- C. Gateway Load Balancer
- D. Classic Load Balancer

**6.** A gaming company needs a load balancer handling millions of UDP requests per second, and its partners need fixed IP addresses to whitelist. What should be used?

- A. Application Load Balancer
- B. Network Load Balancer
- C. Gateway Load Balancer
- D. Amazon CloudFront

**7.** An application runs on EC2 instances in an Auto Scaling group behind an ALB. When the web server process crashes, the instance keeps running and is not replaced. What should be changed?

- A. Increase the maximum capacity
- B. Turn on ELB health checks for the Auto Scaling group
- C. Use a step scaling policy
- D. Move to a spread placement group

**8.** Traffic to an application rises sharply every weekday at 08:30, and users see slow responses for the first 10 minutes. What is the best fix?

- A. Target tracking with a lower CPU target
- B. Scheduled or predictive scaling to add capacity before 08:30
- C. Larger instance types
- D. Sticky sessions on the load balancer

**9.** A database on EC2 needs 80,000 consistent IOPS on durable storage. Which EBS volume type should be used?

- A. gp3
- B. st1
- C. io2 Block Express
- D. sc1

**10.** A data processing task takes about 30 minutes per file, and the team wants no servers to manage. What should be used?

- A. AWS Lambda
- B. Amazon ECS on AWS Fargate
- C. EC2 with Auto Scaling
- D. Amazon Lightsail

### Answers

| Q | Answer | Why the others are wrong |
| --- | --- | --- |
| 1 | C | Compute Savings Plans cover any family, Region, Fargate and Lambda; Instance Savings Plans are tied to one family; On-Demand has no discount; Spot can be interrupted |
| 2 | B | Interruptible, restartable and cost-sensitive is Spot's exact use case; the others cost more |
| 3 | B | Per-core / per-socket licences need visibility of the physical server, which only Dedicated Hosts give |
| 4 | C | Cluster puts instances close together in one AZ; spread and partition separate them; several AZs adds latency |
| 5 | B | Path-based routing is a layer 7 feature of the ALB; NLB works at layer 4; GWLB is for appliances; Classic is legacy |
| 6 | B | NLB handles UDP at extreme scale and has static IPs per AZ; ALB is HTTP only and has no static IPs; CloudFront is a CDN |
| 7 | B | With only EC2 health checks, a running instance counts as healthy even if the app is down; capacity and policies don't detect failures |
| 8 | B | Scaling ahead of a known peak avoids the delay of reacting after load rises; bigger instances and sticky sessions don't address timing |
| 9 | C | io2 gives high, consistent provisioned IOPS; gp3 tops out far lower by default; st1 and sc1 are HDDs |
| 10 | B | Lambda has a 15-minute limit; Fargate runs containers with no servers to manage; EC2 and Lightsail need servers managed |

## Practice tasks and checkpoint

Move to week 4 when you pass the checkpoint below and score 70% or more on 30 practice questions on EC2, ELB and Auto Scaling.

**Practice tasks (about 7 hours across the week):**

- [ ] Watch the course videos on EC2, EBS, ELB, Auto Scaling, Lambda and containers.
- [ ] Redo Lab 2 from memory, without the steps, then clean up. Time yourself: aim for under 40 minutes.
- [ ] Draw the Lab 2 architecture from memory, then redraw it with the instances in private subnets and a NAT Gateway per AZ.
- [ ] Write one line per purchase option saying when you'd use it, and one line per EBS volume type.
- [ ] Do 30 practice questions on EC2, ELB and Auto Scaling, and review every wrong answer.
- [ ] Add to your "decision notes": purchase options; EBS vs instance store; ALB vs NLB vs GWLB; scaling policies; Lambda vs Fargate vs EC2.

**Checkpoint (no notes, before starting week 4):**

- [ ] Given a workload, pick the instance family and purchase option and say why.
- [ ] Explain how to move an EBS volume to another AZ and to another Region.
- [ ] Explain what happens, step by step, when an instance in an ASG behind an ALB fails.
- [ ] Pick ALB, NLB or GWLB for 3 different scenarios.
- [ ] Say when you'd choose Lambda, Fargate or EC2 for a new application.
