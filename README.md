# AWS Solutions Architect Associate (SAA-C03) study guide

An 8-week plan to prepare for the AWS Certified Solutions Architect – Associate exam, with weekly topics, hands-on labs, decision rules and exam technique.

Last updated: Dec 2026

**Weekly guides:**

- [Week 1 – Cloud foundations and IAM](weeks/week-01-foundations-iam.md)
- [Week 2 – Networking (VPC and Route 53)](weeks/week-02-networking.md)
- [Week 3 – Compute, load balancing and scaling](weeks/week-03-compute-scaling.md)

**Interview practice:**

- [Weeks 1–2 – IAM and networking (44 questions with model answers)](interview/weeks-01-02-iam-networking.md)

## Exam at a glance

The exam is 65 questions in 130 minutes, and you need 720 out of 1,000 to pass. The questions are scenarios, not trivia: each one describes a business need and asks for the best AWS design.

| Item | Detail |
| --- | --- |
| Questions | 65 total: 50 scored, 15 unscored (you can’t tell which) |
| Question types | Multiple choice (1 correct of 4) and multiple response (2+ correct of 5+) |
| Time | 130 minutes (non-native English speakers can request +30 min) |
| Passing score | 720 on a 100 to 1,000 scale; total score, not per domain |
| Cost | 150 USD, at a Pearson VUE centre or online proctored |
| Valid for | 3 years |
| Recommended experience | About 1 year hands-on with AWS (not mandatory) |

| Domain | Weight | What it really tests |
| --- | --- | --- |
| 1. Design Secure Architectures | 30% | IAM, encryption (KMS), VPC security, S3 policies, Cognito, WAF/Shield |
| 2. Design Resilient Architectures | 26% | Multi-AZ, Auto Scaling, load balancers, decoupling with SQS/SNS, backup and DR |
| 3. Design High-Performing Architectures | 24% | Choosing the right compute, storage, database, caching and networking |
| 4. Design Cost-Optimized Architectures | 20% | Pricing models, storage classes, right-sizing, cost tools |

Source: [official SAA-C03 exam guide](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.pdf). Check the [AWS exam page](https://aws.amazon.com/certification/certified-solutions-architect-associate/) for the current price before booking.

## How to use this plan

The plan runs 8 weeks at about 10 to 12 hours a week. It assumes you know basic IT (what a server, IP address and database are) but are new to AWS.

**Adjust the length to your starting point:**

- Already have Cloud Practitioner or work with AWS: compress to 6 weeks (merge weeks 1 and 2, shorten week 7).
- New to IT altogether: stretch to 10 to 12 weeks, and add a networking basics week (IP, subnets, CIDR, DNS) before week 1.
- Only 5 to 6 hours a week: double each week’s length.

**A good study block (about 90 minutes):**

1. Recall, 10 min: write down 5 things from the last block from memory, no notes.
2. Concept, 30 min: watch or read the topic, then draw the architecture on paper and explain it out loud.
3. Hands-on lab, 30 min: build it yourself in the AWS console.
4. Practice questions, 20 min: 10 scenario questions; for every wrong answer, write why each option is right or wrong.

**Each week:** watch the course videos for that week’s topics, do the lab, redo it once without the steps, keep a one-page “decision notes” sheet, and do the weekly practice questions.

**Before week 1:**

- [ ] Create your own AWS account (Free plan) and turn on MFA for the root user.
- [ ] Set up a zero-spend budget alert and an IAM admin user, and stop using root.
- [ ] Buy one video course and one practice exam set (see Resources).
- [ ] Block fixed study times in your calendar and pick a target exam date about 9 weeks out.
- [ ] Read the official exam guide once, end to end.

## 8-week roadmap

Book the exam only after two practice exams at 80% or more. Move on each week only after 70% or more on its checkpoint.

```mermaid
flowchart TD
    subgraph F["Foundations (weeks 1-2)"]
        W1["Week 1 · Foundations and IAM"] --> W2["Week 2 · Networking"]
    end
    subgraph C["Core services (weeks 3-5)"]
        W3["Week 3 · Compute"] --> W4["Week 4 · Storage"] --> W5["Week 5 · Databases"]
    end
    subgraph A["Architecture (weeks 6-7)"]
        W6["Week 6 · Serverless"] --> W7["Week 7 · Security, DR, cost"]
    end
    W2 --> W3
    W5 --> W6
    W7 --> W8["Week 8 · Full timed practice exams"]
    W8 --> G{"2 exams at 80%+?"}
    G -- no: fix weak areas --> W8
    G -- yes --> B(["Book and sit the exam"])
```

| Phase | Weeks | Focus |
| --- | --- | --- |
| Foundations | 1 to 2 | Regions, IAM, roles, SCPs; VPC, subnets, NAT, Route 53 |
| Core services | 3 to 5 | EC2, ALB, Auto Scaling; S3, EFS, FSx, Backup; RDS, Aurora, DynamoDB |
| Architecture | 6 to 7 | SQS, SNS, Lambda, API Gateway; KMS, monitoring, DR, cost tools |
| Exam prep | 8 | 3 to 4 full timed exams, review every wrong answer |

## Week-by-week plan

Each week has topics, one lab, practice questions and a checkpoint. Move on only when you score 70% or more on that week’s topic questions.

**Cost warning for labs:** NAT Gateways, RDS instances (especially Multi-AZ) and load balancers are billed by the hour. Delete them the same day; the budget alert catches anything you miss.

### Week 1: Cloud foundations and IAM

- **Topics:** Regions, Availability Zones, edge locations; shared responsibility model; IAM users, groups, roles, policies; policy evaluation (explicit deny wins); MFA; STS and assume-role; AWS Organizations and SCPs; IAM Identity Center; cross-account access.
- **Lab:** Create a group with a read-only S3 policy, add a user, test access. Create an EC2 role and attach it to an instance; confirm no access keys are stored on it.
- **Practice:** Read 3 JSON policies and say in plain words what each allows. 20 practice questions on IAM.
- **Checkpoint:** Explain why a role beats access keys on EC2, and what an SCP can and can’t do.

Full guide with concepts, labs and questions: [Week 1](weeks/week-01-foundations-iam.md)

### Week 2: Networking (VPC and Route 53)

- **Topics:** VPC, CIDR, public vs private subnets, route tables, Internet Gateway, NAT Gateway; security groups (stateful) vs NACLs (stateless); VPC endpoints (gateway vs interface), PrivateLink; VPC peering vs Transit Gateway; Site-to-Site VPN vs Direct Connect; Route 53 routing policies (simple, weighted, latency, failover, geolocation).
- **Lab:** Build a VPC by hand: 2 public and 2 private subnets across 2 AZs, IGW, NAT Gateway, route tables. Launch an instance in the private subnet and reach S3 through a gateway endpoint.
- **Practice:** Draw the VPC from memory. 25 practice questions on networking.
- **Checkpoint:** Trace a packet from the internet to a private instance and back, naming every hop.

Full guide with concepts, labs and questions: [Week 2](weeks/week-02-networking.md)

### Week 3: Compute, load balancing and scaling

- **Topics:** EC2 instance families; On-Demand, Reserved, Savings Plans, Spot, Dedicated; placement groups; EBS volume types (gp3, io2, st1, sc1), snapshots, instance store; AMIs; ALB vs NLB vs Gateway Load Balancer; Auto Scaling (target tracking, step, scheduled, predictive); Lambda basics; ECS, EKS, Fargate; Elastic Beanstalk.
- **Lab:** ALB in front of an Auto Scaling group across 2 AZs; stress the CPU and watch it scale out. Deploying a WordPress (LAMP) site on EC2 is a good extra exercise.
- **Practice:** 30 practice questions on EC2, ELB and ASG.
- **Checkpoint:** Given a workload, pick the purchase option and load balancer and say why.

Full guide with concepts, labs and questions: [Week 3](weeks/week-03-compute-scaling.md)

### Week 4: Storage

- **Topics:** S3 storage classes, lifecycle rules, versioning, replication (CRR, SRR), encryption options, bucket policies vs ACLs, presigned URLs, Object Lock, Transfer Acceleration; EFS vs FSx (Windows, Lustre, NetApp ONTAP); Storage Gateway types; DataSync, Transfer Family, Snow Family; AWS Backup.
- **Lab:** Static website on S3 behind CloudFront with Origin Access Control. Add a lifecycle rule to move objects to Glacier.
- **Practice:** 30 practice questions on storage.
- **Checkpoint:** Match 6 access patterns to the cheapest correct S3 class.

### Week 5: Databases and caching

- **Topics:** RDS engines; Multi-AZ (availability) vs read replicas (read scaling); Aurora, Aurora Serverless, Aurora Global Database; RDS Proxy; DynamoDB (on-demand vs provisioned, DAX, global tables, streams, TTL); ElastiCache Redis vs Memcached; Redshift; picking SQL vs NoSQL.
- **Lab:** RDS MySQL with Multi-AZ, then add a read replica; force a failover. Create a DynamoDB table and query it. Delete the RDS instance afterwards.
- **Practice:** 30 practice questions on databases.
- **Checkpoint:** Explain the difference between Multi-AZ and read replicas without notes.

### Week 6: Decoupling, serverless and edge

- **Topics:** SQS standard vs FIFO, visibility timeout, dead-letter queues; SNS and fan-out; EventBridge; Kinesis Data Streams vs Data Firehose; Step Functions; API Gateway; Lambda limits and concurrency; CloudFront vs Global Accelerator; analytics overview (Athena, Glue, EMR, QuickSight, Lake Formation).
- **Lab:** Serverless CRUD app with API Gateway + Lambda + DynamoDB. Add an SQS queue with a dead-letter queue.
- **Practice:** 30 practice questions on integration and serverless.
- **Checkpoint:** Redesign a tightly coupled order system using SQS and SNS.

### Week 7: Security services, monitoring, DR and cost

- **Topics:** KMS (customer managed keys, key policies), Secrets Manager vs Parameter Store, ACM; WAF, Shield, GuardDuty, Inspector, Macie, Security Hub; CloudTrail, CloudWatch (metrics, alarms, logs), AWS Config; DR strategies (backup and restore, pilot light, warm standby, multi-site) with RTO and RPO; cost tools (Cost Explorer, Budgets, Compute Optimizer, Trusted Advisor); the Well-Architected Framework’s 6 pillars.
- **Lab:** Turn on a CloudTrail trail and a CloudWatch alarm that emails you. Encrypt an S3 bucket with a customer managed KMS key.
- **Practice:** First full timed practice exam (65 questions, 130 minutes).
- **Checkpoint:** Rank the 4 DR strategies by cost and recovery time.

### Week 8: Practice exams and final review

- **Topics:** No new content. Full timed exams, review every wrong answer, revisit weak domains.
- **Lab:** Rebuild one earlier lab from memory (VPC or ALB + ASG).
- **Practice:** 3 to 4 full timed practice exams across the week, each reviewed the same or next day.
- **Checkpoint:** 2 consecutive practice exams at 80% or more, then book the exam.

## Decision rules

Most questions turn on a keyword in the scenario. Use this table as flashcards: cover the right column and answer from the left.

| If the question says... | The answer is usually... |
| --- | --- |
| Least operational overhead | A managed or serverless service (Lambda, Fargate, DynamoDB, Aurora Serverless) |
| Decouple components, absorb spikes | SQS between producer and consumer |
| One message to many subscribers | SNS fan-out to multiple SQS queues |
| Real-time streaming, ordered, replayable | Kinesis Data Streams |
| Load streaming data into S3 or Redshift, no code | Amazon Data Firehose |
| High availability for a database | RDS Multi-AZ |
| Scale database reads | Read replicas, or ElastiCache in front |
| Single-digit millisecond key-value at any scale | DynamoDB (microseconds: add DAX) |
| Shared file system for Linux instances | EFS |
| Windows file shares, SMB, Active Directory | FSx for Windows File Server |
| High-performance computing, ML training files | FSx for Lustre |
| Private instance needs to reach S3 or DynamoDB | Gateway VPC endpoint (free) |
| Private instance needs internet for updates | NAT Gateway in a public subnet |
| Connect many VPCs and on-premises networks | Transit Gateway |
| Dedicated, consistent link to on-premises | Direct Connect (VPN as quick or backup option) |
| Layer 7, path or host routing | Application Load Balancer |
| Static IP, extreme performance, TCP/UDP | Network Load Balancer |
| Global static IPs, non-HTTP, fast failover | Global Accelerator |
| Cache static content at the edge | CloudFront |
| Block SQL injection or by country | WAF |
| Store and rotate database passwords | Secrets Manager |
| Who made this API call? | CloudTrail |
| Was this resource compliant over time? | AWS Config |
| Find sensitive data (PII) in S3 | Macie |
| Interruptible, flexible batch jobs, cheapest | Spot Instances |
| Steady 1 or 3-year usage, flexible instance type | Compute Savings Plans |
| Unknown or changing S3 access patterns | S3 Intelligent-Tiering |
| Rarely accessed archive, hours to restore is fine | S3 Glacier Deep Archive |
| Migrate 100s of TB with limited bandwidth | Snowball Edge |
| Lowest DR cost, hours of downtime acceptable | Backup and restore |
| Near-zero downtime across Regions | Multi-site active-active |

## Resources

One video course plus one practice exam set is enough; more sources mostly add overlap. Pick one from each row.

| Use | Pick one | Notes |
| --- | --- | --- |
| Main video course | Stephane Maarek’s SAA-C03 course on Udemy, or Adrian Cantrill’s SAA-C03 course (learn.cantrill.io) | Maarek is faster and exam-focused; Cantrill is deeper with more labs, better if you are new to IT |
| Free alternative | freeCodeCamp’s full SAA-C03 course on YouTube | Good if budget is tight |
| Practice exams | Tutorials Dojo (Jon Bonso) SAA-C03 practice exams | Closest to the real exam style; the explanations are the real value |
| Official practice | AWS Skill Builder: free Official Practice Question Set, plus the Official Practice Exam | Use in week 8 to check exam feel |
| Reference | [Official exam guide](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.pdf) and AWS FAQs for S3, EC2, VPC, RDS, SQS | The FAQs answer many tricky edge cases |

**How to use practice exams:** don’t burn them early. Use topic-wise sets in weeks 1 to 6, and keep the full timed exams for weeks 7 and 8. Reviewing a 65-question exam properly takes 2 to 3 hours, which is where most of the learning happens.

## Readiness check and exam day

You are ready when you score 80% or more on two fresh, timed practice exams in a row. Tutorials Dojo scores tend to run a little below the real exam, so 80% there is a safe margin.

**Ready to book when:**

- [ ] 2 consecutive full timed practice exams at 80% or more
- [ ] No domain below 70% in the practice exam breakdown
- [ ] You can draw a 3-tier, Multi-AZ architecture from memory and explain each part
- [ ] You can explain every row of the decision rules table without looking

**Exam technique to practise in weeks 7 and 8:**

- Read the last sentence first: it says what is being optimised (cost, performance, least effort, availability).
- Eliminate the 2 clearly wrong options, then compare the remaining 2 on that requirement.
- Flag anything over 2 minutes and move on; aim to finish with 20 minutes left for flagged questions.
- Never leave a question blank: there is no penalty for guessing.
- For multiple response questions, the question says how many to pick.

**Exam day:**

- Online proctored: run the system check the day before, clear the desk, use a quiet room, have a government photo ID ready.
- Test centre: arrive 30 minutes early with ID.
- A pass or fail email usually arrives within a few days, and the full score report within 5 business days.
- After passing, AWS gives a 50% discount voucher for your next exam.
