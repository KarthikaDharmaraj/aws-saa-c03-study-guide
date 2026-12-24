# Week 2: Networking (VPC and Route 53)

[← Back to the study guide](../README.md)

This week covers how traffic moves inside AWS and between AWS and the outside world. Networking questions appear in all four exam domains, and almost every later topic (EC2, RDS, load balancers, Lambda in a VPC) sits on top of a VPC.

## Goals and study plan

By the end of week 2 you can build a VPC with public and private subnets by hand, and explain every hop a packet takes from the internet to a private server and back.

**Week 2 goals:**

- Explain CIDR blocks and split a VPC into subnets.
- Explain what makes a subnet public or private (it is the route table, not the name).
- Choose between an Internet Gateway, NAT Gateway and VPC endpoint for a given traffic need.
- Compare security groups and network ACLs.
- Choose between VPC peering, Transit Gateway, Site-to-Site VPN and Direct Connect.
- Pick the right Route 53 routing policy for a scenario.

### Study block 1 (about 90 min): VPC building blocks

1. **Recall, 10 min:** write down 5 things from week 1 (IAM) from memory.
2. **Concept, 30 min:** CIDR, subnets, route tables, Internet Gateway, NAT Gateway (notes below). Draw the target VPC on paper before touching the console.
3. **Lab 1, 40 min:** build the VPC by hand.
4. **Wrap-up, 10 min:** explain out loud why a subnet is "public".

### Study block 2 (about 90 min): Security and private access

1. **Recall quiz, 10 min:** the 5 quiz questions below, no notes.
2. **Concept, 20 min:** security groups vs NACLs, VPC endpoints.
3. **Lab 2, 25 min:** public web server, then block it with a NACL.
4. **Lab 3, 35 min:** private instance, NAT Gateway, then an S3 gateway endpoint.

### Study block 3 (about 60 min): Hybrid connectivity and DNS

1. **Concept, 30 min:** peering, Transit Gateway, VPN, Direct Connect, Route 53 routing policies.
2. **Practice questions, 30 min:** the 10 questions below. For each one, write why every wrong option is wrong.

## The target architecture

This is what you build in the labs. Keep it open while you work.

```mermaid
flowchart TB
    Internet((Internet))
    IGW[Internet Gateway]
    S3[(Amazon S3)]
    Internet <--> IGW
    subgraph VPC["VPC lab-vpc 10.0.0.0/16 · eu-central-1"]
        subgraph AZa["AZ eu-central-1a"]
            PubA["Public subnet 10.0.1.0/24<br/>web server · NAT Gateway"]
            PrivA["Private subnet 10.0.11.0/24<br/>private server"]
        end
        subgraph AZb["AZ eu-central-1b"]
            PubB["Public subnet 10.0.2.0/24"]
            PrivB["Private subnet 10.0.12.0/24"]
        end
        GWE[S3 gateway endpoint]
    end
    IGW <--> PubA
    IGW <--> PubB
    PrivA -- "0.0.0.0/0 via NAT" --> PubA
    PrivA -- "S3 traffic, stays on AWS network" --> GWE --> S3
```

| Route table | Destination | Target | Meaning |
| --- | --- | --- | --- |
| public-rt | 10.0.0.0/16 | local | Traffic inside the VPC stays inside |
| public-rt | 0.0.0.0/0 | Internet Gateway | Everything else goes to the internet |
| private-rt | 10.0.0.0/16 | local | Traffic inside the VPC stays inside |
| private-rt | 0.0.0.0/0 | NAT Gateway | Outbound-only internet, for updates |
| private-rt | S3 prefix list (pl-xxxx) | Gateway endpoint | S3 traffic goes privately |

## VPC basics: CIDR, subnets and routing

A VPC (Virtual Private Cloud) is your own private network inside one AWS Region. You choose its IP range, cut it into subnets, and decide where traffic can go with route tables.

### CIDR in 5 minutes

A CIDR block like `10.0.0.0/16` describes a range of IP addresses. The number after the slash says how many bits are fixed; the rest are free for addresses.

| CIDR | Fixed bits | Addresses | Typical use |
| --- | --- | --- | --- |
| 10.0.0.0/16 | 16 | 65,536 | A whole VPC (the largest AWS allows) |
| 10.0.1.0/24 | 24 | 256 | One subnet |
| 10.0.1.0/28 | 28 | 16 | The smallest subnet AWS allows |

**Quick rule:** each extra bit halves the size. /24 is 256, /25 is 128, /26 is 64, /27 is 32, /28 is 16.

**AWS keeps 5 addresses in every subnet.** In 10.0.1.0/24: .0 (network address), .1 (VPC router), .2 (DNS), .3 (reserved for future use) and .255 (broadcast). So a /24 gives 251 usable addresses, not 256. The exam asks this.

**Private ranges** (not routed on the internet): 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16. VPCs normally use these.

### Subnets

- A subnet is a slice of the VPC's range that lives in **exactly one Availability Zone**.
- To survive an AZ failure, you put matching subnets in at least 2 AZs.
- Subnet ranges in one VPC can't overlap.

### What makes a subnet public or private

A subnet is **public** if its route table has a route `0.0.0.0/0 → Internet Gateway`. That's the whole definition. The name you give it changes nothing.

| Piece | What it does |
| --- | --- |
| Route table | A list of rules: "traffic to this destination goes to this target". Each subnet uses exactly one. Every route table has a `local` route so everything inside the VPC can talk. |
| Internet Gateway (IGW) | The VPC's door to the internet, both directions. One per VPC, highly available, free. |
| Public IPv4 address | An instance in a public subnet also needs a public IP (or Elastic IP) to be reached from the internet. |
| NAT Gateway | Lets instances in a **private** subnet start connections to the internet (for updates), while nobody on the internet can start a connection to them. Lives in a public subnet, needs an Elastic IP, billed per hour and per GB. |
| Elastic IP | A fixed public IPv4 address you own until you release it. |

**NAT Gateway facts for the exam:**

- It is a managed AWS service that scales automatically. The old do-it-yourself alternative, a "NAT instance", is an EC2 instance you manage yourself; exam answers almost always prefer the NAT Gateway.
- A NAT Gateway lives in **one AZ**. For high availability, put one NAT Gateway in each AZ, and point each private subnet at the NAT Gateway in its own AZ.
- It only allows traffic started from inside. For inbound traffic from the internet, use a load balancer in the public subnet instead.

**Default VPC:** every Region has one ready-made, with public subnets in each AZ. It is handy for quick tests, but companies don't run production in it.

**In companies:** VPCs are planned with non-overlapping ranges across all accounts and offices (for example 10.10.0.0/16 for prod, 10.20.0.0/16 for dev), because two networks with the same range can't later be connected. Teams usually have three tiers of subnets per AZ: public (load balancers and NAT only), private (application servers) and isolated (databases, no internet route at all). It is all built with Terraform or CloudFormation, not by hand.

## Security groups and network ACLs

Two layers of firewall protect a VPC. Security groups protect each instance; network ACLs protect each subnet.

| | Security group | Network ACL (NACL) |
| --- | --- | --- |
| Attached to | An instance's network interface | A subnet |
| Rules | Allow only | Allow and deny |
| State | **Stateful:** if a request is allowed in, the reply is automatically allowed out | **Stateless:** replies must be allowed separately, including ephemeral ports 1024–65535 |
| Rule order | All rules are checked together | Rules are checked in number order; the first match wins |
| Default | New SG: no inbound, all outbound | Default NACL: allows all in and out |
| Can reference | Other security groups (for example "allow port 3306 from the web-sg") | IP ranges only |

**Exam patterns:**

- "Block one specific malicious IP address" → NACL deny rule (security groups can't deny).
- "Allow the app servers to reach the database" → database SG allows port 3306 from the app SG, not from an IP range.
- "Traffic gets in but replies never arrive" → a NACL is missing the outbound ephemeral port rule.

**In companies:** almost all filtering is done with security groups that reference each other (web-sg → app-sg → db-sg), because servers' IPs change all the time. NACLs are left at the default or used for a few broad blocks. On top of that, companies use AWS WAF in front of web apps and AWS Network Firewall for central inspection.

## VPC endpoints: reaching AWS services privately

By default, calling S3 or DynamoDB from a VPC goes over the public internet (through an IGW or NAT). A VPC endpoint keeps that traffic on the AWS network.

| | Gateway endpoint | Interface endpoint (PrivateLink) |
| --- | --- | --- |
| Services | **Only S3 and DynamoDB** | Most AWS services (SQS, KMS, Secrets Manager, ECR, also S3) and partners' services |
| How it works | A route in the route table pointing to the endpoint | A network interface with a private IP in your subnet |
| Cost | **Free** | Billed per hour per AZ, plus per GB |
| Reachable from on-premises | No | Yes (over VPN or Direct Connect) |

**Exam pattern:** "Private instances need to read from S3, at the lowest cost, without internet access" → S3 gateway endpoint. Also: a gateway endpoint saves NAT Gateway data charges, which are significant for large S3 traffic.

**PrivateLink** also lets a company offer its own service to other VPCs or customers privately, without peering the networks.

**In companies:** an S3 gateway endpoint is added to every VPC by default, both for security and to cut NAT costs. Companies with strict rules run "no internet" VPCs and reach every AWS service through interface endpoints.

## Connecting networks together

| Option | What it connects | Key facts |
| --- | --- | --- |
| VPC peering | 2 VPCs (same or different account or Region) | One-to-one. **Not transitive:** if A peers with B and B with C, A can't reach C. Ranges must not overlap. |
| Transit Gateway | Many VPCs and on-premises networks | A central hub; transitive routing. Use when there are more than a handful of VPCs. |
| Site-to-Site VPN | On-premises network to AWS | Encrypted tunnel over the internet. Ready in hours; speed depends on the internet. |
| Direct Connect (DX) | On-premises data centre to AWS | A private physical line. Consistent speed and latency; takes weeks to set up; **not encrypted by default** (add VPN over DX or MACsec if needed). |
| Client VPN | Individual laptops to AWS | For people working remotely. |

**Exam patterns:**

- "Connect 50 VPCs and the on-premises network with the least management" → Transit Gateway.
- "Consistent, high-bandwidth private connection" → Direct Connect.
- "Quick to set up" or "backup for Direct Connect" → Site-to-Site VPN.
- "Encrypted and private dedicated connection" → VPN over Direct Connect.

**In companies:** larger companies run a hub-and-spoke network with a Transit Gateway in a central networking account, shared to all other accounts. They usually have two Direct Connect lines in different locations for resilience, with a VPN as the last-resort backup.

## Route 53: DNS and routing policies

Route 53 is AWS's DNS service: it turns names like `shop.example.com` into IP addresses, and can send different users to different places.

**Record types to know:**

- **A / AAAA:** name to IPv4 / IPv6 address.
- **CNAME:** name to another name. Not allowed at the root of a domain (`example.com`).
- **Alias:** AWS-specific. Points a name, **including the root domain**, at an AWS resource such as a load balancer, CloudFront or an S3 website. Free queries. Exam answers prefer Alias over CNAME for AWS targets.

**Routing policies:**

| Policy | Sends users to... | Typical scenario |
| --- | --- | --- |
| Simple | One resource (or a random one of several IPs) | A single web server |
| Weighted | Several resources by percentage | Send 10% of traffic to a new version |
| Latency | The Region with the lowest latency for that user | Global app in several Regions |
| Failover | Primary, or secondary if the primary's health check fails | Active-passive disaster recovery |
| Geolocation | A resource based on the user's country or continent | Show EU users an EU site, for legal or language reasons |
| Geoproximity | Based on distance, with a "bias" to shift traffic | Move more traffic towards one Region |
| Multivalue answer | Up to 8 healthy records, picked at random | Simple client-side load spreading with health checks |
| IP-based | Based on the user's IP range | Route a known ISP's customers to a specific endpoint |

**Health checks** let Route 53 stop sending traffic to an unhealthy endpoint. Failover routing depends on them.

**Exam trap:** latency is not the same as geolocation. Latency picks the fastest Region; geolocation picks by where the user is, whatever the speed.

**In companies:** public domains and internal private hosted zones (DNS names that only resolve inside the VPC, like `db.internal`) are both managed in Route 53, usually as code. Weighted routing is a common way to roll out a new version gradually.

## Lab 1: Build the VPC by hand (40 min)

You build the network from the diagram above, piece by piece, so you see what the console's "VPC and more" wizard normally hides. Everything in this lab is free.

**Before starting:** sign in as your admin user (not root) and select the **Europe (Frankfurt) eu-central-1** Region. Console labels change occasionally; if a button has a slightly different name, look for the nearest match.

### Step 1: Create the VPC

1. Search **VPC** and open the VPC console. Click **Create VPC**.
2. Choose **VPC only** (not "VPC and more"; you build the rest yourself).
3. Name tag: `lab-vpc`.
4. IPv4 CIDR block: **IPv4 CIDR manual input**, enter `10.0.0.0/16`.
5. IPv6: **No IPv6 CIDR block**. Tenancy: **Default**.
6. Click **Create VPC**.

Why: /16 gives 65,536 addresses, the most a VPC allows, so there's room to add subnets later. Default tenancy means shared hardware; Dedicated costs much more.

7. With `lab-vpc` selected, **Actions → Edit VPC settings**, tick **Enable DNS hostnames**, **Save**.

Why: instances then get DNS names like `ec2-3-120-...compute.amazonaws.com`, and VPC endpoints and some services rely on DNS working inside the VPC.

### Step 2: Create 4 subnets

1. Left menu **Subnets**, **Create subnet**. VPC ID: `lab-vpc`.
2. Add the first subnet, then click **Add new subnet** for each of the others:

| Subnet name | Availability Zone | IPv4 subnet CIDR block |
| --- | --- | --- |
| public-a | eu-central-1a | 10.0.1.0/24 |
| public-b | eu-central-1b | 10.0.2.0/24 |
| private-a | eu-central-1a | 10.0.11.0/24 |
| private-b | eu-central-1b | 10.0.12.0/24 |

3. Click **Create subnet**.

Why the numbering: 1 and 2 for public, 11 and 12 for private makes the tier obvious from the IP address alone, which helps when reading logs later. At this point all 4 subnets are private, because nothing routes to the internet yet.

### Step 3: Create and attach the Internet Gateway

1. Left menu **Internet gateways**, **Create internet gateway**. Name: `lab-igw`. **Create internet gateway**.
2. On the success banner, click **Attach to a VPC** (or **Actions → Attach to VPC**). Choose `lab-vpc`, **Attach internet gateway**.

Why: an IGW does nothing until it is attached, and a VPC can have only one.

### Step 4: Public route table

1. Left menu **Route tables**, **Create route table**. Name: `public-rt`. VPC: `lab-vpc`. **Create route table**.
2. Tab **Routes**, **Edit routes**, **Add route**:
   - Destination: `0.0.0.0/0` (meaning "any address not matched by a more specific route")
   - Target: **Internet Gateway**, then pick `lab-igw`
3. **Save changes**. You now see two routes: `10.0.0.0/16 → local` and `0.0.0.0/0 → igw-...`.
4. Tab **Subnet associations**, **Edit subnet associations**, tick `public-a` and `public-b`, **Save associations**.

Why: this step is what makes those two subnets public. AWS always picks the most specific matching route, so traffic to 10.0.x.x stays local, and everything else goes to the internet.

### Step 5: Auto-assign public IPs in the public subnets

1. **Subnets**, select `public-a`, **Actions → Edit subnet settings**.
2. Tick **Enable auto-assign public IPv4 address**, **Save**.
3. Repeat for `public-b`.

Why: an instance needs both a route to the IGW and a public IP to be reachable. With this setting, instances launched here get one automatically. Note that AWS charges a small hourly fee for every public IPv4 address in use.

### Step 6: Private route table

1. **Route tables**, **Create route table**. Name: `private-rt`. VPC: `lab-vpc`. **Create**.
2. Leave the routes as they are: only `local`.
3. Tab **Subnet associations**, **Edit subnet associations**, tick `private-a` and `private-b`, **Save associations**.

Why: subnets that you don't associate with a table use the VPC's **main route table**. Giving private subnets their own explicit table is clearer and safer: if someone later adds an internet route to the main table by mistake, the private subnets aren't affected.

**Check it worked:** in **Your VPCs**, select `lab-vpc` and open the **Resource map** tab. You see the 4 subnets, the 2 route tables and the IGW, with lines showing which subnets use which table. Compare it with the diagram at the top.

### What companies do instead

- The VPC is defined in Terraform or CloudFormation and created in seconds, identically for dev, test and prod. Building one by hand is only done for learning.
- IP ranges come from a central plan (often managed with **Amazon VPC IP Address Manager**, IPAM), so no two VPCs ever overlap.
- Private subnets have no public IPs at all; only load balancers and NAT Gateways sit in public subnets.
- **VPC Flow Logs** are turned on for every VPC, recording which connections were accepted or rejected, for security investigations.

## Lab 2: Public web server and a NACL block (25 min)

You launch a web server in a public subnet, reach it from your browser, then block it at the subnet level with a network ACL. Use a Free tier eligible instance and terminate it the same day.

### Step 1: Security group for the web server

1. **EC2 → Security Groups → Create security group**.
2. Name: `web-sg`. Description: `Allow HTTP from anywhere`. VPC: `lab-vpc`.
3. **Inbound rules → Add rule**: Type **HTTP** (port 80), Source **Anywhere-IPv4** (0.0.0.0/0).
4. Leave the outbound rule as it is (all traffic allowed). **Create security group**.

Why: the security group allows web traffic in. Because security groups are stateful, the replies go back out automatically, with no outbound rule needed for them.

### Step 2: Launch the web server

1. **EC2 → Instances → Launch instances**. Name: `web-public`.
2. AMI: **Amazon Linux 2023**. Instance type: the one marked **Free tier eligible**. Key pair: **Proceed without a key pair**.
3. **Network settings → Edit**:
   - VPC: `lab-vpc`
   - Subnet: `public-a`
   - Auto-assign public IP: **Enable** (already set by Lab 1)
   - Firewall: **Select existing security group**, choose `web-sg`
4. Expand **Advanced details**, scroll to **User data**, and paste:

```bash
#!/bin/bash
dnf install -y httpd
echo "<h1>Hello from $(hostname -f)</h1>" > /var/www/html/index.html
systemctl enable --now httpd
```

5. **Launch instance**.

What the user data script does: it runs once, as root, the first time the instance boots.

- `#!/bin/bash` tells Linux to run the file with the bash shell.
- `dnf install -y httpd` installs the Apache web server. `dnf` is Amazon Linux's package manager; `-y` answers "yes" to its questions automatically. This download needs the internet, which works because the instance is in a public subnet.
- `echo "..." > /var/www/html/index.html` writes a small web page into Apache's default folder. `$(hostname -f)` is replaced by the server's own name, so you can see which server answered.
- `systemctl enable --now httpd` starts Apache now (`--now`) and also on every reboot (`enable`).

### Step 3: Test it

1. Wait until the instance shows **2/2 checks passed** (2 to 3 minutes).
2. Select it and copy its **Public IPv4 address**.
3. In a new browser tab, open `http://<that-address>`. Type `http://`, not `https://`, because there's no certificate.
4. **Expected:** "Hello from ip-10-0-1-xx...". The private IP in the name starts with 10.0.1, which proves it is in `public-a`.

If it doesn't load: check the browser didn't switch to https, check the instance has a public IP, check `web-sg` allows port 80, and check `public-a` uses `public-rt`.

### Step 4: Block it with a network ACL

1. **VPC → Network ACLs → Create network ACL**. Name: `public-nacl`. VPC: `lab-vpc`. **Create**.
2. Select it, tab **Subnet associations → Edit subnet associations**, tick `public-a`, **Save changes**.
3. Reload the web page. **Expected: it times out.** A new custom NACL denies everything until you add rules; you see only the `*` deny rule at the bottom.
4. Tab **Inbound rules → Edit inbound rules → Add new rule**: Rule number `100`, Type **HTTP (80)**, Source `0.0.0.0/0`, **Allow**. Save.
5. Reload the page. **Expected: still times out.** The request gets in, but the reply can't get out.
6. Tab **Outbound rules → Edit outbound rules → Add new rule**: Rule number `100`, Type **Custom TCP**, Port range `1024-65535`, Destination `0.0.0.0/0`, **Allow**. Save.
7. Reload. **Expected: works again.**

Why step 5 fails: NACLs are stateless. Your browser connects from a random high port (the "ephemeral" port, between 1024 and 65535), and the server's reply goes back to that port. The NACL must allow it explicitly. This is a favourite exam scenario.

8. To finish, put `public-a` back on the default NACL: open the **default** NACL of `lab-vpc` (marked **Default: Yes**), **Subnet associations → Edit**, tick `public-a`, save. Then delete `public-nacl`.

### What companies do instead

- Web servers are never reached directly. They sit in private subnets behind an **Application Load Balancer** in the public subnets, usually with **HTTPS** and a certificate from AWS Certificate Manager.
- Software is baked into a ready-made image (an AMI built with tools like EC2 Image Builder or Packer), not installed with a script at every boot, so servers start faster and identically.
- NACLs are mostly left at the default "allow all". Filtering happens in security groups and AWS WAF.

## Lab 3: Private instance, NAT Gateway and S3 gateway endpoint (35 min)

You launch a server with no public IP, connect to it privately, give it outbound internet through a NAT Gateway, then replace the NAT path to S3 with a free gateway endpoint.

**Cost note:** the NAT Gateway and its Elastic IP are billed by the hour (a few cents per hour in Frankfurt). Create it only when you reach Step 4 and delete it the same session. Everything else here is free or covered by the free tier.

### Step 1: Role for the private server

1. **IAM → Roles → Create role**. Trusted entity: **AWS service**, use case **EC2**, **Next**.
2. Tick **AmazonS3ReadOnlyAccess**, **Next**. Role name: `EC2-S3-ReadOnly`. **Create role**.

This is the same role as in week 1, which you deleted during cleanup.

### Step 2: Launch the private server

1. **EC2 → Security Groups → Create security group**. Name: `private-sg`. Description: `SSH from inside the VPC`. VPC: `lab-vpc`. Inbound rule: Type **SSH** (22), Source **Custom** `10.0.0.0/16`. **Create**.
2. **Launch instances**. Name: `app-private`. Amazon Linux 2023, Free tier eligible type, **Proceed without a key pair**.
3. **Network settings → Edit**: VPC `lab-vpc`, Subnet `private-a`, Auto-assign public IP **Disable**, existing security group `private-sg`.
4. **Advanced details → IAM instance profile**: `EC2-S3-ReadOnly`.
5. **Launch instance**.

Why SSH only from 10.0.0.0/16: the server should never accept connections from the internet. Only something inside the VPC may connect to it.

### Step 3: Connect through an EC2 Instance Connect Endpoint

The server has no public IP, so the normal browser connection can't reach it. An EC2 Instance Connect Endpoint is a free AWS-managed entry point inside your VPC that lets you open a terminal on private instances.

1. **VPC → Endpoints → Create endpoint**.
2. Name: `lab-eice`. Type (service category): **EC2 Instance Connect Endpoint**.
3. VPC: `lab-vpc`. Subnet: `private-a`. Security group: the VPC's **default** security group (it allows all outbound traffic, which the endpoint needs to reach port 22 on your instance).
4. **Create endpoint**. Wait until the status is **Available** (it can take several minutes).
5. **EC2 → Instances**, select `app-private`, **Connect**, tab **EC2 Instance Connect**. For the connection type, choose **Connect using a Private IP** (in some console versions: **Connect using EC2 Instance Connect Endpoint**), select `lab-eice`, **Connect**.

Now test from the private server:

```bash
curl -I --max-time 10 https://aws.amazon.com
```

- `curl` requests a web address; `-I` asks only for the response headers, which is enough to prove the connection works.
- `--max-time 10` gives up after 10 seconds instead of hanging.
- **Expected: it fails** with a timeout. The private route table has no route to the internet.

### Step 4: Add a NAT Gateway

1. **VPC → NAT gateways → Create NAT gateway**.
2. Name: `lab-nat`. Subnet: **public-a** (it must be in a public subnet, so it can reach the IGW). Connectivity type: **Public**.
3. Click **Allocate Elastic IP**. **Create NAT gateway**. Wait until the state is **Available** (1 to 2 minutes).
4. **Route tables → private-rt → Routes → Edit routes → Add route**: Destination `0.0.0.0/0`, Target **NAT Gateway**, `lab-nat`. **Save changes**.
5. Back in the private server's terminal, run the same `curl` command again. **Expected: it works** and shows `HTTP/2 200`.

The path now: private server → private-rt → NAT Gateway in public-a → public-rt → Internet Gateway → internet. The reply comes back the same way. Nobody on the internet can start a connection to the private server, because it still has no public IP.

### Step 5: Replace the NAT path to S3 with a gateway endpoint

1. **Route tables → private-rt → Routes → Edit routes**. Click **Remove** next to the `0.0.0.0/0 → nat-...` route. **Save changes**.
2. In the terminal:

```bash
aws s3 ls --region eu-central-1 --cli-read-timeout 10 --cli-connect-timeout 10
```

- `aws s3 ls` lists the buckets in the account, using the role's permissions.
- `--region eu-central-1` makes the CLI call the Frankfurt S3 address, the one the endpoint will serve.
- The two timeout options make it give up after 10 seconds instead of retrying for minutes.
- **Expected: it fails** (connection timeout). There's no path to S3 at all now.

3. **VPC → Endpoints → Create endpoint**. Name: `lab-s3-gateway`. Type: **AWS services**. Search `s3`, select the entry ending `.s3` whose **Type** column says **Gateway**.
4. VPC: `lab-vpc`. Route tables: tick `private-rt`. Policy: **Full access**. **Create endpoint**.
5. Look at `private-rt`'s routes. A new route appeared: destination `pl-xxxxxxxx` (the "prefix list" of S3's IP ranges in Frankfurt), target `vpce-...`.
6. Run the same `aws s3 ls` command. **Expected: it works** and lists your buckets (or prints nothing if you have none, without an error).

Point to remember: the server still has no internet access at all (try the `curl` command again; it times out), but it can reach S3 privately and for free.

### Step 6: Clean up (do all of it today)

1. **NAT gateways:** select `lab-nat`, **Actions → Delete NAT gateway**, confirm. Wait until **Deleted**.
2. **Elastic IPs:** select the address the NAT used, **Actions → Release Elastic IP addresses**. An unused Elastic IP is still billed.
3. **EC2 → Instances:** terminate `web-public` and `app-private`.
4. **VPC → Endpoints:** delete `lab-eice` and `lab-s3-gateway`.
5. **EC2 → Security Groups:** delete `web-sg` and `private-sg` (after the instances have terminated).
6. **IAM → Roles:** delete `EC2-S3-ReadOnly`.
7. **Your VPCs:** select `lab-vpc`, **Actions → Delete VPC**. This also deletes its subnets, route tables, the IGW and any remaining NACLs.
8. Next day: check **Billing → Bills** shows nothing unexpected, and that the zero-spend budget sent no alert.

### What companies do instead

- Nobody opens SSH at all. Engineers connect with **AWS Systems Manager Session Manager**, which works through interface endpoints (or a NAT), logs every command, and needs no port 22 and no keys.
- One NAT Gateway **per AZ** for high availability, or a central "egress VPC" behind a Transit Gateway that all accounts share, to save cost.
- S3 and DynamoDB gateway endpoints are in every VPC from day one, with an **endpoint policy** limiting which buckets can be reached, to stop data being copied out to someone else's bucket.

## Recall quiz and practice questions

### Recall quiz (no notes)

1. What makes a subnet public? *(Its route table has 0.0.0.0/0 pointing to an Internet Gateway.)*
2. How many usable IP addresses does a /24 subnet have in AWS? *(251: 256 minus the 5 AWS reserves.)*
3. Which is stateful: a security group or a NACL? *(The security group.)*
4. Which two services can use a gateway endpoint? *(S3 and DynamoDB.)*
5. A peers with B, and B peers with C. Can A reach C? *(No: peering isn't transitive.)*

### 10 practice questions (exam style)

Answer all 10 first, then check the answers.

**1.** Instances in a private subnet must download software updates from the internet. They must not be reachable from the internet. What should be used?

- A. An Internet Gateway route in the private subnet's route table
- B. A NAT Gateway in a public subnet, with a route from the private subnet
- C. Elastic IP addresses on each instance
- D. A VPC gateway endpoint

**2.** An application in private subnets reads terabytes from S3 every day. The NAT Gateway data charges are high. What is the most cost-effective fix?

- A. Move the instances to public subnets
- B. Add an S3 gateway endpoint
- C. Add a second NAT Gateway
- D. Use S3 Transfer Acceleration

**3.** A company must block traffic from one specific IP address to all instances in a subnet. What should it use?

- A. A security group deny rule
- B. A network ACL deny rule
- C. A route table blackhole route
- D. AWS Shield Standard

**4.** A company has 40 VPCs across several accounts and needs them all, plus its data centre, to communicate with the least operational overhead. What should it use?

- A. VPC peering between every pair of VPCs
- B. AWS Transit Gateway
- C. A Site-to-Site VPN from each VPC
- D. Internet Gateways in every VPC

**5.** A company needs a dedicated, consistent-latency connection from its data centre to AWS, and the traffic must be encrypted. What should it use?

- A. Direct Connect alone
- B. Site-to-Site VPN alone
- C. A Site-to-Site VPN running over Direct Connect
- D. VPC peering

**6.** A web server's security group allows inbound HTTP. The subnet's custom NACL allows inbound port 80 but users still can't load the page. What is the most likely cause?

- A. The security group needs an outbound rule for port 80
- B. The NACL is missing an outbound rule for ephemeral ports 1024–65535
- C. The Internet Gateway is not attached to the subnet
- D. The instance needs an Elastic IP

**7.** A company runs its application in eu-central-1 and us-east-1 and wants each user sent to the Region that responds fastest for them. Which Route 53 routing policy should it use?

- A. Geolocation
- B. Weighted
- C. Latency
- D. Simple

**8.** A company wants its root domain `example.com` to point to an Application Load Balancer. Which record should it create?

- A. A CNAME record
- B. An Alias record
- C. An MX record
- D. A TXT record

**9.** A company runs one NAT Gateway in AZ a. When AZ a fails, instances in AZ b lose internet access. How should it be redesigned?

- A. Make the NAT Gateway larger
- B. Create a NAT Gateway in each AZ and route each AZ's private subnets to their own NAT Gateway
- C. Replace the NAT Gateway with an Internet Gateway
- D. Add a second Elastic IP to the NAT Gateway

**10.** Private instances must call AWS Secrets Manager without any internet access. What should be used?

- A. A gateway endpoint for Secrets Manager
- B. An interface VPC endpoint (PrivateLink) for Secrets Manager
- C. A NAT Gateway
- D. VPC peering with the Secrets Manager VPC

### Answers

| Q | Answer | Why the others are wrong |
| --- | --- | --- |
| 1 | B | A makes the subnet public; C exposes instances to the internet; D only reaches S3 and DynamoDB |
| 2 | B | Gateway endpoints are free and skip the NAT; A is insecure; C adds cost; D speeds up long-distance uploads, not this |
| 3 | B | Security groups can only allow; a route table can't filter by source; Shield is DDoS protection |
| 4 | B | Transit Gateway is a hub with transitive routing; full peering needs hundreds of connections; C and D don't connect the VPCs together |
| 5 | C | Direct Connect alone isn't encrypted; VPN alone isn't dedicated; peering doesn't reach on-premises |
| 6 | B | NACLs are stateless, so replies need an outbound rule; SGs are stateful; IGWs attach to the VPC, not subnets; a public IP already works |
| 7 | C | Latency picks the fastest Region; geolocation picks by country; weighted splits by percentage |
| 8 | B | Alias works at the root domain and for AWS targets; CNAME isn't allowed at the root; MX and TXT are for email and text |
| 9 | B | A NAT Gateway lives in one AZ, so you need one per AZ; size and extra IPs don't help; an IGW would make subnets public |
| 10 | B | Only S3 and DynamoDB have gateway endpoints; a NAT uses the internet; you can't peer with AWS's service VPC |

## Practice tasks and checkpoint

Move to week 3 when you pass the checkpoint below and score 70% or more on 25 networking practice questions.

**Practice tasks (about 7 hours across the week):**

- [ ] Watch the course videos on VPC, endpoints, hybrid connectivity and Route 53.
- [ ] Redo Lab 1 from memory, without the steps. Check your result with the VPC **Resource map**, then delete it.
- [ ] Draw the target architecture from memory, including every route table entry.
- [ ] Split `10.0.0.0/16` into 4 equal subnets, then into 8. Write each CIDR and its usable address count.
- [ ] Do 25 networking practice questions from your practice exam set and review every wrong answer.
- [ ] Add to your one-page "decision notes": IGW vs NAT vs endpoint; SG vs NACL; peering vs Transit Gateway; VPN vs Direct Connect; the Route 53 policies.

**Checkpoint (no notes, before starting week 3):**

- [ ] Trace a request from a browser on the internet to a web server in a public subnet and back, naming every hop and rule that's checked.
- [ ] Explain why a private instance can download updates through a NAT Gateway but can't be reached from the internet.
- [ ] Explain stateful vs stateless with the ephemeral port example.
- [ ] Say when to use a gateway endpoint, an interface endpoint and a NAT Gateway.
- [ ] Pick the Route 53 policy for: a gradual release, active-passive DR, EU-only content, and fastest Region.
