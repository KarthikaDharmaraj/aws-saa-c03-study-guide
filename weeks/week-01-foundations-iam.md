# Week 1: Cloud foundations and IAM

[← Back to the study guide](../README.md)

This week covers where AWS runs and who can do what in an account. IAM appears in almost every exam question about security, so it is worth getting solid now.

## Goals and study plan

By the end of week 1 you can secure a new AWS account, write and read a simple IAM policy, and explain why EC2 uses roles instead of access keys.

**Week 1 goals:**

- Explain Regions, Availability Zones and edge locations, and how to choose a Region.
- Explain the shared responsibility model with 3 examples each side.
- Create users, groups, roles and policies, and predict whether a request is allowed or denied.
- Explain what AWS Organizations and SCPs do, and what they can’t do.

### Study block 1 (about 90 min): Foundations and IAM basics

1. **Warm-up, 10 min:** write down what “the cloud” means to you. The short answer: someone else’s data centres, rented by the second, controlled through an API.
2. **Concept, 25 min:** global infrastructure and shared responsibility (notes below). Draw a Region with 3 AZs on paper.
3. **Concept, 15 min:** IAM users, groups and policies. Read the sample JSON policy line by line.
4. **Lab 0, 20 min:** secure your new account (MFA, budget, admin user).
5. **Lab 1, 15 min:** group, policy and test user. Finish later if time runs out.
6. **Wrap-up, 5 min:** write the 3 most important things you learned, in your own words.

### Study block 2 (about 90 min): Roles, policy evaluation, Organizations

1. **Recall quiz, 10 min:** the 5 quiz questions below, no notes.
2. **Concept, 20 min:** roles and STS. Why temporary credentials beat long-term keys.
3. **Concept, 15 min:** policy evaluation logic. Work through the 3 allow/deny puzzles on paper.
4. **Concept, 10 min:** Organizations, SCPs, Identity Center, cross-account roles.
5. **Lab 2, 20 min:** IAM role for EC2, then prove there are no keys on the instance.
6. **Practice questions, 15 min:** the 10 questions below. For each one, write why every wrong option is wrong.

## Global infrastructure and shared responsibility

AWS runs in Regions, each Region holds several isolated Availability Zones, and the exam expects every production design to span at least 2 AZs.

### Global infrastructure

| Term | What it is | Why it matters on the exam |
| --- | --- | --- |
| Region | A geographic area, for example eu-central-1 (Frankfurt) | Data stays in the Region you pick unless you copy it out |
| Availability Zone (AZ) | One or more data centres with separate power and networking, a few km apart, linked by low-latency fibre | Multi-AZ = survives a data centre failure |
| Edge location | A smaller site used by CloudFront and Route 53 to serve users close to them | Speeds up delivery of content worldwide |
| Local Zone / Wavelength | Extensions of a Region into a city or a 5G network | Single-digit millisecond latency for specific users |

**How to choose a Region (4 factors, in this order):**

1. **Compliance:** where must the data legally stay? A Luxembourg bank’s customer data may have to stay in the EU.
2. **Latency:** pick the Region closest to the users.
3. **Service availability:** new services don’t launch in every Region at once.
4. **Price:** the same instance costs different amounts in different Regions.

**Global vs regional services:** IAM, Route 53, CloudFront and WAF on CloudFront are global. Almost everything else (EC2, VPC, RDS, S3 buckets) lives in one Region. S3 bucket names, however, are globally unique.

**In companies:** teams usually pick one primary Region close to their customers and a second Region for disaster recovery. A company in Luxembourg typically runs in Frankfurt (eu-central-1) or Ireland (eu-west-1), with the other as DR.

### Shared responsibility model

AWS secures the cloud itself; the customer secures what they put in it. The line moves depending on how managed the service is.

| AWS is responsible for | The customer is responsible for |
| --- | --- |
| Physical data centres, guards, hardware | Who has access (IAM users, roles, MFA) |
| Host hardware and the virtualisation layer | Data and its encryption |
| Network between AZs and Regions | Security groups and network rules |
| Patching the OS of managed services (RDS, Lambda) | Patching the OS on EC2 instances |
| Hardware disposal | Application code and its configuration |

**Memory aid:** the 3-service ladder. On EC2 the customer patches the OS. On RDS AWS patches the OS, but the customer still controls database users and encryption. On Lambda the customer only owns code, permissions and data. The more managed the service, the less the customer patches.

**Exam trap:** “Who patches the guest OS on EC2?” The customer. “Who patches the OS under RDS?” AWS.

## IAM: identities, policies and evaluation

IAM answers one question for every API call: is this identity allowed to do this action on this resource? Everything is denied unless a policy allows it, and an explicit deny always wins.

### The building blocks

| Item | What it is | Typical use |
| --- | --- | --- |
| Root user | The email you signed up with; can do everything, including closing the account | Only for a few account-level tasks; lock it away with MFA |
| IAM user | A person or app with long-term credentials (password and/or access keys) | Small accounts, labs, legacy apps |
| IAM group | A collection of users; policies attached to the group apply to all members | “Developers”, “ReadOnly”, “Admins” |
| IAM role | An identity with no password or keys; whoever assumes it gets temporary credentials | EC2, Lambda, cross-account access, SSO users |
| Policy | A JSON document listing what is allowed or denied | Attached to a user, group, role or resource |

Groups can’t be nested, and a group is not an identity: you can’t log in as a group or name it in a resource policy.

### Reading a policy line by line

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::reports-bucket",
        "arn:aws:s3:::reports-bucket/*"
      ],
      "Condition": {
        "Bool": { "aws:MultiFactorAuthPresent": "true" }
      }
    }
  ]
}
```

- **Version:** always “2012-10-17”, the current policy language version. It is not today’s date.
- **Statement:** a list of rules; a policy can hold many.
- **Effect:** Allow or Deny.
- **Action:** the API calls, written service:Action. `s3:ListBucket` lists the bucket’s contents; `s3:GetObject` downloads a file. `s3:*` would mean every S3 action.
- **Resource:** the ARN (Amazon Resource Name) the actions apply to. The bucket ARN covers ListBucket; the `/*` ARN covers the objects inside it. Forgetting one of the two is the most common beginner bug.
- **Condition (optional):** extra rules. Here the call is allowed only if the user signed in with MFA.

Try saying the whole policy in one sentence: “Users with this policy can list and download files from reports-bucket, but only after signing in with MFA.”

### Policy types to know

| Type | Attached to | Example |
| --- | --- | --- |
| AWS managed policy | Users, groups, roles | ReadOnlyAccess, AmazonS3FullAccess (maintained by AWS) |
| Customer managed policy | Users, groups, roles | Your own reusable policy, versioned |
| Inline policy | One identity only | A one-off rule; deleted with the identity |
| Resource-based policy | A resource (S3 bucket, SQS queue, KMS key) | Bucket policy allowing another account to read |
| Permissions boundary | A user or role | Caps the maximum permissions, even if more are granted |
| SCP | An account or OU in Organizations | Caps what any identity in that account can do |
| Trust policy | A role | Says who may assume the role |

### How AWS decides allow or deny

1. Start from deny: by default, every request is denied.
2. Check all policies that apply. If any has an explicit Deny that matches, the answer is Deny. Stop.
3. If an SCP or permissions boundary applies and doesn’t allow the action, the answer is Deny.
4. If an identity policy or resource policy has a matching Allow, the answer is Allow.
5. Otherwise, the answer is Deny (implicit deny).

**Puzzles to work through on paper (answers in brackets):**

- Your group allows `s3:*` on all buckets. An inline policy on your user denies `s3:DeleteObject`. Can you delete a file? \[No: explicit deny wins.\]
- Your user has no policies. The bucket policy allows your user ARN to `s3:GetObject`. Can you download? \[Yes, within the same account a resource policy alone can allow.\]
- You have AdministratorAccess. The SCP on your account allows only EC2 and S3. Can you create a DynamoDB table? \[No: the SCP caps the account, even for admins.\]

### Roles and temporary credentials

A role is a set of permissions anyone trusted can borrow. When something assumes a role, AWS STS (Security Token Service) hands back temporary credentials: an access key, a secret key and a session token, valid from 15 minutes up to 12 hours. When they expire, they are useless if stolen.

Every role has two policies: the **trust policy** (who can assume it, for example `ec2.amazonaws.com`) and the **permissions policy** (what it can do once assumed).

**In companies:** almost nobody has an IAM user with access keys any more. People sign in through a company identity provider (Microsoft Entra ID, Okta) via IAM Identity Center and get a role. Applications on EC2, Lambda or containers use roles. Long-term access keys are treated as a security incident waiting to happen, and security tools flag any key older than 90 days.

**Least privilege:** give only the actions and resources needed. Companies start from AWS managed policies in labs, then tighten them with IAM Access Analyzer, which can generate a policy from what an identity actually used in CloudTrail.

## Organizations, SCPs and multi-account access

Companies run many AWS accounts, not one, and AWS Organizations ties them together with central billing and guardrails called SCPs.

**AWS Organizations:**

- One **management account** at the top pays the bill for all member accounts (consolidated billing, with volume discounts shared across accounts).
- Accounts are grouped into **Organizational Units (OUs)**, for example Security, Production, Development, Sandbox.
- Policies attached to an OU apply to every account inside it.

**Service Control Policies (SCPs):**

- An SCP sets the **maximum** permissions for an account. It grants nothing by itself; users still need IAM policies.
- It applies to every user and role in the member account, including that account’s root user.
- It does **not** apply to the management account. Exam questions test this.
- Typical uses: deny all Regions except eu-central-1 and eu-west-1; deny turning off CloudTrail; deny leaving the organization.

**IAM Identity Center (formerly AWS SSO):** one sign-in page for all accounts. Users come from the company directory, and permission sets map to roles in each account. This is the recommended way for people to access a multi-account setup.

**Cross-account access:** to let account B use something in account A, create a role in A whose trust policy names account B. A user in B calls `sts:AssumeRole` and works in A with temporary credentials. No shared passwords, no copied keys.

**Other names to recognise:**

- **AWS Control Tower:** sets up a well-designed multi-account landing zone with Organizations, SCPs and logging in a few clicks.
- **IAM Access Analyzer:** finds resources shared with outside accounts and helps write least-privilege policies.
- **IAM credential report:** a CSV of all users and the state of their passwords, keys and MFA. Useful for audits.
- **Amazon Cognito:** sign-in for an app’s end customers (not employees). It comes back in week 6.

**In companies:** a typical setup has separate accounts per environment (dev, test, prod), a central security account that collects CloudTrail logs, and SCPs blocking risky actions everywhere. Nobody works in the management account day to day. Separate accounts limit the blast radius: a mistake in dev can’t delete production.

## Lab 0: Secure the new account (20 min)

Protect the root user, set up a spending alarm, and create an admin user so you never work as root again. Everything here is free.

**Before starting:** sign up for an AWS account and make sure you can sign in as root (the email and password you registered with). Console menus move occasionally; if a button has a slightly different name, look for the nearest match.

### Step 1: Pick the Region

1. Sign in at console.aws.amazon.com as **Root user**.
2. Top right, next to the account name, open the Region menu and choose **Europe (Frankfurt) eu-central-1**.

Why: Pick the Region closest to you (Frankfurt here). Using one Region for all labs means you always find your resources, and nothing is left running in a Region you forgot about.

### Step 2: Turn on MFA for root

1. Click the account name (top right) and choose **Security credentials**.
2. Under **Multi-factor authentication (MFA)**, click **Assign MFA device**.
3. Name it `root-phone`, choose **Authenticator app**, click **Next**.
4. Open an authenticator app on your phone (Google Authenticator, Microsoft Authenticator or similar) and scan the QR code.
5. Type two consecutive 6-digit codes from the app into **MFA code 1** and **MFA code 2**, then **Add MFA**.

Why: the root user can close the account or run up any bill. A stolen password alone is no longer enough to get in.

### Step 3: Zero-spend budget

1. In the top search bar, type **Billing and Cost Management** and open it.
2. Left menu: **Budgets** then **Create budget**.
3. Choose **Use a template (simplified)**, then **Zero spend budget**.
4. Budget name: `zero-spend`. Email recipients: your email address.
5. Click **Create budget**.

Why: AWS emails you as soon as any charge above 0.01 USD appears, so a forgotten lab resource is caught within a day, not at month end.

### Step 4: Allow IAM users to see billing

1. Account name menu, then **Account**.
2. Scroll to **IAM user and role access to Billing information**, click **Edit**, tick **Activate IAM Access**, **Update**.

Why: by default only root can see billing pages. Without this, your admin user gets “access denied” on the cost pages.

### Step 5: Create an admin group and user

1. Search **IAM** and open it.
2. Left menu **User groups**, **Create group**. Name: `Admins`. Under **Attach permissions policies**, tick **AdministratorAccess**. **Create user group**.
3. Left menu **Users**, **Create user**. User name: your first name plus -admin, for example `firstname-admin`.
4. Tick **Provide user access to the AWS Management Console**. Choose **I want to create an IAM user**. Pick **Custom password**, set a strong one, and untick **Users must create a new password at next sign-in** (you are the only user). **Next**.
5. **Add user to group**, tick `Admins`, **Next**, **Create user**.
6. Copy the **Console sign-in URL** shown on the success page. It looks like `https://123456789012.signin.aws.amazon.com/console`. Save it as a bookmark.

Why a group instead of attaching the policy to the user directly: permissions are managed in one place. When a second person joins, you add them to the group and they get the same access.

### Step 6: MFA for the admin user, then sign out of root

1. Still in IAM, open the new user, tab **Security credentials**, **Assign MFA device**, same steps as step 2 (name it `admin-phone`).
2. Sign out. Open the bookmarked sign-in URL, sign in as the admin user with password and MFA code.
3. From now on, use only this user. Root stays locked away.

**Check it worked:** in IAM, open the **Dashboard**. Under **Security recommendations**, root MFA and the admin user’s MFA both show green.

### What companies do instead

- Root credentials are created once, protected with a **hardware MFA key** (YubiKey), and the password is stored in a company password vault. Root is used only for the handful of tasks that need it, such as changing the account’s support plan.
- People don’t get IAM users. They sign in through **IAM Identity Center** connected to the company directory (Microsoft Entra ID, Okta). When someone leaves the company, disabling them in the directory removes AWS access everywhere at once.
- Budgets and cost alerts are set per account and per team, often sent to a Slack or Teams channel instead of one person’s email.
- New accounts are created from a template (Control Tower) with these settings already applied, not by hand.

## Lab 1: Group, policy and user, then test allow and deny (30 min)

Write your own policy, give it to a test user through a group, and prove three outcomes: an allowed action works, an action not mentioned is implicitly denied, and an explicit deny beats an allow. All free; one small file in S3 costs nothing noticeable.

### Step 1: Create a bucket with one file

1. Signed in as your admin user, Region Frankfurt, search **S3** and open it. Click **Create bucket**.
2. Bucket type: **General purpose**. Bucket name: `week1-lab-` followed by random digits, for example `week1-lab-48213`. Names must be unique across all AWS customers worldwide, which is why the digits are needed.
3. Leave **Block all public access** ticked and everything else as default. Click **Create bucket**.
4. Open the bucket, **Upload**, **Add files**, choose a small text file (create `hello.txt` with one line of text), **Upload**.

Why block public access stays on: the test user gets access through IAM, not through the internet. Public buckets are one of the most common causes of real data leaks.

### Step 2: Write a customer managed policy

1. Open **IAM**, left menu **Policies**, **Create policy**.
2. Switch the editor from **Visual** to **JSON**. Delete what is there and paste this, replacing the bucket name with yours:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "SeeBucketList",
      "Effect": "Allow",
      "Action": ["s3:ListAllMyBuckets", "s3:GetBucketLocation"],
      "Resource": "*"
    },
    {
      "Sid": "ReadLabBucket",
      "Effect": "Allow",
      "Action": ["s3:ListBucket", "s3:GetObject"],
      "Resource": [
        "arn:aws:s3:::week1-lab-48213",
        "arn:aws:s3:::week1-lab-48213/*"
      ]
    }
  ]
}
```

3. **Next**. Policy name: `Week1LabBucketRead`. Description: `Read-only access to the week 1 lab bucket`. **Create policy**.

What each part does:

- **Sid** is just a label, so people can tell statements apart.
- **SeeBucketList:** the console calls `ListAllMyBuckets` to draw the bucket list. Without it, the S3 page shows an error even though the real permission works. `"Resource": "*"` is needed because this action isn’t tied to one bucket.
- **ReadLabBucket:** `ListBucket` (see the file names) on the bucket ARN, and `GetObject` (download) on every object inside it, which is what `/*` means.
- Nothing allows `PutObject` (upload) or `DeleteObject`, so those are implicitly denied.

### Step 3: Group and test user

1. **User groups**, **Create group**, name `LabReaders`, search and tick `Week1LabBucketRead`, **Create user group**.
2. **Users**, **Create user**, name `test-reader`. Tick console access, **I want to create an IAM user**, custom password, untick the forced password change. **Next**.
3. **Add user to group**: tick `LabReaders`. **Next**, **Create user**.

### Step 4: Test as the test user

1. Open a private or incognito browser window, so you stay signed in as admin in the normal window.
2. Go to the account’s sign-in URL from Lab 0 and sign in as `test-reader`.
3. Open **S3**, click the lab bucket, tick `hello.txt`, **Download**. **Expected: works** (allowed by the policy).
4. Click **Upload** and try uploading any file. **Expected: Access Denied** (implicit deny: nothing allows PutObject).
5. Open **EC2** in the same window. **Expected: errors everywhere** (implicit deny: no EC2 permissions at all).

### Step 5: Explicit deny beats allow

1. In the admin window: **IAM**, **Users**, `test-reader`, **Add permissions**, **Create inline policy**, **JSON**, paste:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::week1-lab-48213/*"
    }
  ]
}
```

2. **Next**, name it `DenyDownload`, **Create policy**.
3. In the private window, wait about 10 seconds for the change to spread, then download `hello.txt` again. **Expected: Access Denied.** The group still allows GetObject, but the explicit Deny wins.

Before each click, ask yourself: “What will happen, and why?” Predicting first is the point of the lab.

### Step 6: Clean up

1. Sign out of the private window.
2. **IAM**: delete user `test-reader`, group `LabReaders`, policy `Week1LabBucketRead`.
3. **S3**: open the bucket, select `hello.txt`, **Delete**. Then select the bucket, **Delete**, type its name to confirm.

### What companies do instead

- Policies are written as code (Terraform, CloudFormation or CDK), stored in Git, and reviewed in a pull request before anyone deploys them. Nobody types them into the console in production.
- Access goes to roles or Identity Center permission sets, never to individual users. Inline policies are rare because they are hard to audit.
- Teams check a policy before deploying it with the **IAM policy simulator** or **Access Analyzer policy validation**.
- Explicit denies mostly live in SCPs and permissions boundaries as company-wide guardrails, for example “nobody may delete backup vaults”.

## Lab 2: IAM role for EC2 (30 min)

Give a server permission to read S3 without storing any keys on it, then look at the temporary credentials AWS hands the server. Use a Free tier eligible instance and terminate it the same day.

### Step 1: Create the role

1. **IAM**, left menu **Roles**, **Create role**.
2. Trusted entity type: **AWS service**. Use case: **EC2**. **Next**.
3. Search and tick **AmazonS3ReadOnlyAccess**. **Next**.
4. Role name: `EC2-S3-ReadOnly`. **Create role**.
5. Open the role and look at the **Trust relationships** tab. Note `"Service": "ec2.amazonaws.com"` and `sts:AssumeRole`: this is the trust policy, saying only the EC2 service may assume the role.

Why: the console also creates an **instance profile** with the same name. An instance profile is the container that lets you attach a role to an EC2 instance. The exam sometimes uses that term.

### Step 2: Launch an instance with the role

1. Region Frankfurt. **EC2**, **Launch instance**.
2. Name: `week1-role-test`.
3. AMI: **Amazon Linux 2023** (the default). It comes with the AWS CLI already installed.
4. Instance type: the one marked **Free tier eligible** (usually t3.micro).
5. Key pair: **Proceed without a key pair**. You will connect through the browser instead.
6. Network settings: keep the default VPC, keep **Create security group**, keep **Allow SSH traffic from Anywhere** for this short lab.
7. Expand **Advanced details**. Under **IAM instance profile**, choose `EC2-S3-ReadOnly`.
8. **Launch instance**. Wait until **Instance state** says Running and **Status check** shows 2/2 passed (about 1 to 2 minutes).

### Step 3: Connect and test

1. Select the instance, **Connect**, tab **EC2 Instance Connect**, **Connect**. A terminal opens in the browser.
2. Run each command below and read the output before running the next.

```bash
aws sts get-caller-identity
```

`sts get-caller-identity` asks AWS “who am I right now?”. The answer shows an ARN ending in `assumed-role/EC2-S3-ReadOnly/i-...`. The instance is acting as the role, and the session is named after the instance ID.

```bash
aws s3 ls
```

Lists all buckets in the account. It works because the role allows S3 read actions.

```bash
aws s3 mb s3://week1-should-fail-48213
```

`mb` means make bucket. It fails with AccessDenied: the role is read-only, so creating anything is implicitly denied.

```bash
ls -la ~/.aws
```

Returns “No such file or directory”. There is no credentials file on the server. Nobody ever typed a key in.

### Step 4: See where the credentials come from

The CLI gets temporary keys from the **Instance Metadata Service (IMDS)**, a local address that only the instance itself can reach.

```bash
TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
```

- `curl` sends an HTTP request from the command line; `-s` hides the progress bar.
- `-X PUT` asks IMDS for a session token. This is IMDSv2, the secure version that requires a token first.
- `-H "...ttl-seconds: 300"` asks for a token valid 300 seconds.
- `TOKEN=$( ... )` stores the answer in a variable called TOKEN.

```bash
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/iam/security-credentials/EC2-S3-ReadOnly
```

- Sends the token in a header and asks for the role’s current credentials.
- The output shows `AccessKeyId`, `SecretAccessKey`, `Token` and an `Expiration` time a few hours away. AWS rotates these automatically before they expire.

Key point: these keys are temporary and change on their own. That is why a role is safer than access keys pasted into a config file, which never expire and often end up leaked in Git.

### Step 5: Clean up

1. **EC2**, select the instance, **Instance state**, **Terminate (delete) instance**, confirm.
2. Once terminated: **EC2**, **Security Groups**, delete `launch-wizard-1` (or whatever name the wizard created).
3. **IAM**, **Roles**, delete `EC2-S3-ReadOnly`.

### What companies do instead

- Port 22 is never open to the internet. Engineers connect with **AWS Systems Manager Session Manager**, which needs no open ports and no SSH keys, and logs every session.
- IMDSv2 is enforced on every instance (IMDSv1 turned off), usually by a company-wide rule. This blocks a well-known attack where a hacked web app tricks the server into leaking its role credentials.
- Roles are scoped to exact buckets or tables, not a broad AWS managed policy like AmazonS3ReadOnlyAccess.
- Instances, roles and security groups are created by Terraform or CloudFormation, so they can be rebuilt identically in every environment.

## Recall quiz and practice questions

### Recall quiz (no notes)

1. What is the difference between a Region and an Availability Zone? *(A Region is a geographic area; an AZ is one or more isolated data centres inside it.)*
2. Who patches the operating system on EC2, and who on RDS? *(Customer on EC2; AWS on RDS.)*
3. Name 2 tasks you should do on a new account before anything else. *(MFA on root; create an admin user or Identity Center access; set a budget.)*
4. A user has no policies at all. What can they do? *(Nothing: everything is implicitly denied.)*
5. Why must a read-only S3 policy list both `bucket` and `bucket/*`? *(ListBucket acts on the bucket; GetObject acts on the objects.)*

### 10 practice questions (exam style)

Answer all 10 first, then check the answers.

**1.** An application on EC2 must upload files to S3. What is the most secure way to give it access?

- A. Store an IAM user’s access keys in the application config file
- B. Attach an IAM role with S3 permissions to the instance
- C. Make the bucket public
- D. Store the access keys in environment variables

**2.** A company wants to stop every account in its organization from using any Region outside the EU. What should it use?

- A. An IAM policy on each user
- B. A Service Control Policy on the root OU
- C. A permissions boundary on each role
- D. AWS Config rules

**3.** A developer’s group allows `ec2:*`. An attached policy explicitly denies `ec2:TerminateInstances`. What happens when they try to terminate an instance?

- A. Allowed, because the group allows ec2:\*
- B. Denied, because an explicit deny overrides any allow
- C. Allowed only with MFA
- D. Depends on which policy was attached last

**4.** Which TWO tasks require the root user? (Choose two.)

- A. Creating an IAM user
- B. Changing the account’s support plan
- C. Closing the AWS account
- D. Launching an EC2 instance
- E. Creating an S3 bucket

**5.** Under the shared responsibility model, which is the customer’s responsibility for Amazon RDS?

- A. Patching the database host OS
- B. Replacing failed disks
- C. Managing database users and enabling encryption
- D. Physical security of the data centre

**6.** Account A has a DynamoDB table. An application in account B must read it. What is the recommended approach?

- A. Create an IAM user in A and share its keys with B
- B. Create a role in A that trusts account B, and let B assume it
- C. Copy the table to account B every hour
- D. Make the table public

**7.** A company’s 400 employees already sign in with Microsoft Entra ID. They need access to 30 AWS accounts with one login. Which service fits best?

- A. IAM users in each account
- B. Amazon Cognito
- C. IAM Identity Center
- D. AWS Directory Service only

**8.** A team lead must let developers create IAM roles for their apps, but those roles must never have more than a defined set of permissions. What should be used?

- A. Service Control Policies
- B. Permissions boundaries
- C. Inline policies
- D. IAM groups

**9.** Which factor should be considered FIRST when choosing a Region for an application holding EU customer data?

- A. Price
- B. Number of available services
- C. Data residency and compliance requirements
- D. Number of edge locations

**10.** A security audit needs a list of all IAM users with the status of their passwords, access keys and MFA. What is the fastest way?

- A. Check each user in the console
- B. Download the IAM credential report
- C. Search CloudTrail logs
- D. Use AWS Trusted Advisor

### Answers

| Q | Answer | Why the others are wrong |
| --- | --- | --- |
| 1 | B | A and D store long-term keys that can leak; C exposes data to the internet |
| 2 | B | SCPs cap every identity in every account; A and C need per-identity work and can be changed by admins; Config only reports, it doesn’t block |
| 3 | B | Explicit deny always wins; order of attachment never matters |
| 4 | B, C | Any user with permissions can create users, instances and buckets |
| 5 | C | A, B and D are AWS’s side for a managed service |
| 6 | B | Cross-account roles give temporary credentials; A shares long-term keys; C and D are unsafe or wasteful |
| 7 | C | Identity Center connects to the company directory for multi-account SSO; Cognito is for app end users |
| 8 | B | A boundary caps a role’s maximum permissions; SCPs apply to whole accounts, not just developer-made roles |
| 9 | C | Legal requirements come first; price and services only matter among compliant Regions |
| 10 | B | The credential report is one CSV for all users; the others are slow or don’t show this |

## Practice tasks and checkpoint

Move to week 2 when you pass the checkpoint below and score 70% or more on 20 IAM practice questions.

**Practice tasks (about 7 hours across the week):**

- [ ] Watch the course videos on global infrastructure, IAM and Organizations.
- [ ] Redo Lab 1 alone from scratch, without looking at the steps, then clean up.
- [ ] Write 3 policies in plain English and JSON: read-only on one bucket; full access to one DynamoDB table; deny everything outside eu-central-1.
- [ ] Read the IAM section of the AWS FAQs and note 5 things you didn’t know.
- [ ] Do 20 IAM practice questions from the practice exam set and review every wrong answer.
- [ ] Start your one-page “decision notes” sheet: user vs role, SCP vs boundary, identity vs resource policy.

**Checkpoint (no notes, before starting week 2):**

- [ ] Explain why a role is better than access keys on EC2, including where the role’s credentials come from.
- [ ] Say what an SCP can and can’t do, and that it doesn’t affect the management account.
- [ ] Solve 2 new allow/deny puzzles (make some up, or take them from practice questions).
- [ ] Read an unseen JSON policy and say in one sentence what it allows.
- [ ] List the 4 factors for choosing a Region, compliance first.
