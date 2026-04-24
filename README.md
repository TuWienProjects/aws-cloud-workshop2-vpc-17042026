# AWS 101 Workshop: Build a Website on AWS

This document is a reusable runbook for the AWS 101 workshop lab. It keeps the original flow but reorganizes it into clear **setup**, **execution**, **verification**, and **cleanup** steps so the workshop can be repeated later without re-reading the raw console walk-through.

> **Learning note:** This lab is designed for learning core AWS building blocks, not for production hardening. Simplified choices — such as using HTTP instead of HTTPS for the load balancer listener — are called out explicitly throughout this guide.

---

## Table of Contents

1. [Workshop Overview](#workshop-overview)
2. [Prerequisites](#prerequisites)
3. [Phase 1 – Setup: Networking (VPC)](#phase-1--setup-networking-vpc)
4. [Phase 2 – Setup: Security Groups](#phase-2--setup-security-groups)
5. [Phase 3 – Setup: IAM Role and Instance Profile](#phase-3--setup-iam-role-and-instance-profile)
6. [Phase 4 – Execution: EC2 Instance](#phase-4--execution-ec2-instance)
7. [Phase 5 – Execution: Web Server via Session Manager](#phase-5--execution-web-server-via-session-manager)
8. [Phase 6 – Execution: Application Load Balancer](#phase-6--execution-application-load-balancer)
9. [Phase 7 – Execution: S3 Static Assets](#phase-7--execution-s3-static-assets)
10. [Phase 8 – Verification](#phase-8--verification)
11. [Phase 9 – Cleanup](#phase-9--cleanup)
12. [Optional Challenge: Auto Scaling](#optional-challenge-auto-scaling)

---

## Workshop Overview

The lab builds a simple web application stack on AWS using the following services:

| Service | Purpose |
|---|---|
| Amazon VPC | Isolated network with public and private subnets |
| Security Groups | Stateful firewall rules for EC2 and ALB |
| IAM Role & Instance Profile | Grants EC2 permission to use Systems Manager |
| Amazon EC2 | Virtual machine running the web server |
| AWS Systems Manager – Session Manager | Browser-based shell access without SSH keys |
| Application Load Balancer (ALB) | Distributes HTTP traffic to EC2 |
| Amazon S3 | Stores static website assets |
| Auto Scaling (optional) | Demonstrates horizontal scaling |

**Architecture at a glance:**

```
Internet → ALB (public subnet) → EC2 (private subnet) → S3 (static assets)
```

---

## Prerequisites

- An AWS account with console access.
- Permissions to create VPC, EC2, IAM, ELB, and S3 resources (or an account provided by the workshop organizer).
- A modern web browser (Chrome, Firefox, or Edge).
- No local tooling is required — every step uses the AWS Management Console.

---

## Phase 1 – Setup: Networking (VPC)

> All resources in this phase live under **VPC → Your VPCs** in the AWS Console.

### 1.1 Create the VPC

1. Open the **VPC** console and choose **Create VPC**.
2. Select **VPC only**.
3. Set the following values:

   | Field | Value |
   |---|---|
   | Name tag | `workshop-vpc` |
   | IPv4 CIDR block | `10.0.0.0/16` |
   | Tenancy | Default |

4. Choose **Create VPC**.

### 1.2 Create Subnets

Create **two public subnets** and **two private subnets** spread across two Availability Zones (AZs). This gives the ALB the two AZs it requires.

Navigate to **VPC → Subnets → Create subnet**, then create each subnet listed below:

| Name | VPC | AZ | CIDR |
|---|---|---|---|
| `workshop-public-1` | `workshop-vpc` | AZ `a` (e.g. `eu-central-1a`) | `10.0.1.0/24` |
| `workshop-public-2` | `workshop-vpc` | AZ `b` (e.g. `eu-central-1b`) | `10.0.2.0/24` |
| `workshop-private-1` | `workshop-vpc` | AZ `a` | `10.0.3.0/24` |
| `workshop-private-2` | `workshop-vpc` | AZ `b` | `10.0.4.0/24` |

After creation, **enable auto-assign public IPv4** for each public subnet:

1. Select the subnet → **Actions → Edit subnet settings**.
2. Check **Enable auto-assign public IPv4 address** → **Save**.

### 1.3 Create and Attach an Internet Gateway

1. Navigate to **VPC → Internet Gateways → Create internet gateway**.
2. Name it `workshop-igw` and choose **Create**.
3. Select `workshop-igw` → **Actions → Attach to VPC** → select `workshop-vpc` → **Attach**.

### 1.4 Configure Route Tables

**Public route table** (used by public subnets):

1. Go to **VPC → Route Tables → Create route table**.
2. Name: `workshop-public-rt`, VPC: `workshop-vpc` → **Create**.
3. Select the new route table → **Routes → Edit routes → Add route**:
   - Destination: `0.0.0.0/0`
   - Target: `workshop-igw`
   - **Save changes**.
4. Go to **Subnet associations → Edit subnet associations**, add `workshop-public-1` and `workshop-public-2`, then **Save**.

**Private route table** (default; no internet route needed):

The default route table created with the VPC is used for private subnets. Associate `workshop-private-1` and `workshop-private-2` with it:

1. Select the default route table for `workshop-vpc`.
2. **Subnet associations → Edit subnet associations** → add both private subnets → **Save**.

> **Note:** Private subnets have no route to the internet. EC2 in these subnets reaches AWS APIs through a VPC endpoint (or a NAT Gateway in production). Session Manager uses VPC endpoints or the public Systems Manager endpoint — see Phase 3 for the IAM setup that enables this.

---

## Phase 2 – Setup: Security Groups

### 2.1 ALB Security Group

1. Navigate to **EC2 → Security Groups → Create security group**.
2. Configure:

   | Field | Value |
   |---|---|
   | Name | `workshop-alb-sg` |
   | Description | `Allow inbound HTTP from internet` |
   | VPC | `workshop-vpc` |

3. **Inbound rules → Add rule**:

   | Type | Protocol | Port | Source |
   |---|---|---|---|
   | HTTP | TCP | 80 | `0.0.0.0/0` |

   > **Learning note:** The lab uses HTTP (port 80) for simplicity. A production setup would use HTTPS (port 443) with an ACM certificate.

4. Leave outbound rules as the default (all traffic) and choose **Create security group**.

### 2.2 EC2 Security Group

1. Create another security group:

   | Field | Value |
   |---|---|
   | Name | `workshop-ec2-sg` |
   | Description | `Allow inbound HTTP from ALB only` |
   | VPC | `workshop-vpc` |

2. **Inbound rules → Add rule**:

   | Type | Protocol | Port | Source |
   |---|---|---|---|
   | HTTP | TCP | 80 | `workshop-alb-sg` (select the SG, not a CIDR) |

3. Choose **Create security group**.

> Restricting the EC2 inbound to the ALB security group means EC2 instances are **not** reachable directly from the internet.

---

## Phase 3 – Setup: IAM Role and Instance Profile

EC2 needs an IAM role with the `AmazonSSMManagedInstanceCore` policy so that Systems Manager Session Manager can connect without SSH.

### 3.1 Create the IAM Role

1. Open the **IAM** console → **Roles → Create role**.
2. Trusted entity type: **AWS service**.
3. Use case: **EC2** → **Next**.
4. Search for and attach the managed policy: `AmazonSSMManagedInstanceCore` → **Next**.
5. Role name: `workshop-ec2-ssm-role` → **Create role**.

### 3.2 Verify the Instance Profile

AWS automatically creates an instance profile with the same name as the role (`workshop-ec2-ssm-role`). No extra steps are needed; it will be referenced when launching EC2.

---

## Phase 4 – Execution: EC2 Instance

### 4.1 Launch an EC2 Instance

1. Open the **EC2** console → **Instances → Launch instances**.
2. Configure the instance:

   | Field | Value |
   |---|---|
   | Name | `workshop-web-server` |
   | AMI | Amazon Linux 2023 (latest, 64-bit x86) |
   | Instance type | `t2.micro` (free-tier eligible) |
   | Key pair | **Proceed without a key pair** (Session Manager is used instead) |
   | VPC | `workshop-vpc` |
   | Subnet | `workshop-private-1` |
   | Auto-assign public IP | Disable |
   | Security group | `workshop-ec2-sg` |
   | IAM instance profile | `workshop-ec2-ssm-role` |

3. Expand **Advanced details**. In the **User data** field, paste the following script to install Apache on first boot:

   ```bash
   #!/bin/bash
   yum update -y
   yum install -y httpd
   systemctl start httpd
   systemctl enable httpd
   echo "<h1>Hello from $(hostname -f)</h1>" > /var/www/html/index.html
   ```

4. Choose **Launch instance**.

### 4.2 Confirm the Instance is Running

1. Navigate to **EC2 → Instances**.
2. Wait until the **Instance state** shows **Running** and all **Status checks** pass (typically 1–2 minutes).

---

## Phase 5 – Execution: Web Server via Session Manager

Session Manager provides a browser-based shell session to the EC2 instance without opening port 22 or managing SSH keys.

### 5.1 Connect to the Instance

1. Select `workshop-web-server` in the EC2 console.
2. Choose **Connect → Session Manager → Connect**.
3. A terminal tab opens in the browser.

### 5.2 Verify the Web Server

Run the following commands in the session:

```bash
# Confirm Apache is running
sudo systemctl status httpd

# Test local HTTP response
curl http://localhost
```

Expected output of the `curl` command:

```html
<h1>Hello from ip-10-0-3-xxx.eu-central-1.compute.internal</h1>
```

### 5.3 (Optional) Customize the Home Page

```bash
sudo bash -c 'echo "<h1>AWS Workshop – $(hostname -f)</h1>" > /var/www/html/index.html'
```

---

## Phase 6 – Execution: Application Load Balancer

### 6.1 Create a Target Group

1. Navigate to **EC2 → Target Groups → Create target group**.
2. Target type: **Instances**.
3. Configure:

   | Field | Value |
   |---|---|
   | Name | `workshop-tg` |
   | Protocol | HTTP |
   | Port | 80 |
   | VPC | `workshop-vpc` |
   | Health check path | `/` |

4. Choose **Next**.
5. Register targets: select `workshop-web-server` → **Include as pending below** → **Create target group**.

### 6.2 Create the ALB

1. Navigate to **EC2 → Load Balancers → Create load balancer**.
2. Choose **Application Load Balancer → Create**.
3. Configure:

   | Field | Value |
   |---|---|
   | Name | `workshop-alb` |
   | Scheme | Internet-facing |
   | IP address type | IPv4 |
   | VPC | `workshop-vpc` |
   | Subnets | `workshop-public-1`, `workshop-public-2` |
   | Security group | `workshop-alb-sg` |

4. **Listeners and routing**: keep the default HTTP:80 listener and set the default action to forward to `workshop-tg`.
5. Choose **Create load balancer**.

### 6.3 Wait for the ALB to Become Active

1. Go to **EC2 → Load Balancers**.
2. Wait until the **State** column shows **Active** (typically 2–3 minutes).
3. Copy the **DNS name** (e.g. `workshop-alb-1234567890.eu-central-1.elb.amazonaws.com`) — this is needed in Phase 8.

---

## Phase 7 – Execution: S3 Static Assets

This phase creates an S3 bucket to host static files (images, CSS, JavaScript) that the web page can reference.

### 7.1 Create an S3 Bucket

1. Open the **S3** console → **Create bucket**.
2. Configure:

   | Field | Value |
   |---|---|
   | Bucket name | `workshop-static-<your-account-id>` (must be globally unique) |
   | AWS Region | Same region as the EC2 instance |
   | Block all public access | Keep **enabled** (use bucket policy below instead of making it fully public) |

3. Choose **Create bucket**.

### 7.2 Upload a Sample Asset

1. Open the bucket → **Upload → Add files**.
2. Upload any small image or text file (e.g. `logo.png`).
3. Choose **Upload**.

### 7.3 Generate a Pre-signed URL (optional verification)

To verify the upload without making the bucket public:

1. Select the object → **Object actions → Share with a presigned URL**.
2. Set expiry to **5 minutes** → **Create presigned URL**.
3. Open the URL in a browser to confirm the file is accessible.

> **Learning note:** For a production site you would either serve static assets through Amazon CloudFront (which can access private S3 buckets via an Origin Access Control) or use an S3 bucket policy scoped to the CloudFront distribution. Making the bucket entirely public is not recommended.

---

## Phase 8 – Verification

### 8.1 Check Target Group Health

1. Navigate to **EC2 → Target Groups → workshop-tg → Targets**.
2. Confirm the `workshop-web-server` target shows **Status: healthy**.

If the target is **unhealthy**, check:
- The EC2 instance is in **Running** state.
- Apache (`httpd`) is active: reconnect via Session Manager and run `sudo systemctl status httpd`.
- The `workshop-ec2-sg` inbound rule allows HTTP from `workshop-alb-sg`.

### 8.2 Access the Website Through the ALB

1. Open a browser and navigate to the ALB DNS name copied in Phase 6.3 (use `http://`, not `https://`):

   ```
   http://workshop-alb-1234567890.eu-central-1.elb.amazonaws.com
   ```

2. You should see the HTML page served by Apache:

   ```
   Hello from ip-10-0-3-xxx.eu-central-1.compute.internal
   ```

### 8.3 End-to-End Checklist

| Check | Expected Result |
|---|---|
| ALB DNS resolves | Yes |
| ALB returns HTTP 200 | Yes |
| Page content served by EC2 | `Hello from…` message visible |
| Direct access to EC2 private IP blocked | Connection refused / timed out |
| S3 bucket pre-signed URL works | Asset renders in browser |

---

## Phase 9 – Cleanup

Delete resources **in the following order** to avoid dependency errors. All steps are performed in the AWS Console.

> **Important:** Skipping cleanup will incur ongoing charges for the ALB and EC2 instance.

| Step | Resource | Console Path | Action |
|---|---|---|---|
| 1 | Application Load Balancer | EC2 → Load Balancers | Select `workshop-alb` → Actions → Delete |
| 2 | Target Group | EC2 → Target Groups | Select `workshop-tg` → Actions → Delete |
| 3 | EC2 Instance | EC2 → Instances | Select `workshop-web-server` → Instance state → Terminate |
| 4 | S3 Bucket | S3 | Empty the bucket first, then delete the bucket |
| 5 | IAM Role | IAM → Roles | Select `workshop-ec2-ssm-role` → Delete |
| 6 | Security Groups | EC2 → Security Groups | Delete `workshop-ec2-sg`, then `workshop-alb-sg` |
| 7 | Subnets | VPC → Subnets | Delete all four `workshop-*` subnets |
| 8 | Route Table | VPC → Route Tables | Delete `workshop-public-rt` |
| 9 | Internet Gateway | VPC → Internet Gateways | Detach from VPC, then delete `workshop-igw` |
| 10 | VPC | VPC → Your VPCs | Delete `workshop-vpc` |

---

## Optional Challenge: Auto Scaling

Once the baseline setup is working, extend it with an Auto Scaling Group (ASG) to demonstrate horizontal scaling.

### Challenge Overview

Replace the single `workshop-web-server` EC2 instance with an ASG that launches instances automatically using the same AMI and configuration.

### Steps

1. **Create a Launch Template**
   - EC2 → Launch Templates → Create launch template.
   - Use the same settings as Phase 4 (AMI, instance type, security group, IAM profile, user data).
   - Name: `workshop-lt`.

2. **Create an Auto Scaling Group**
   - EC2 → Auto Scaling Groups → Create Auto Scaling group.
   - Name: `workshop-asg`.
   - Launch template: `workshop-lt`.
   - VPC and subnets: `workshop-private-1`, `workshop-private-2`.
   - Attach to existing load balancer: choose `workshop-tg`.
   - Desired / Minimum / Maximum capacity: `2` / `1` / `4`.
   - Enable **ELB health checks**.

3. **Verify Scaling**
   - Navigate to EC2 → Target Groups → `workshop-tg` → Targets.
   - You should see two healthy instances.
   - Refresh the ALB URL several times; the `hostname` in the response will alternate between instances.

4. **Test Scale-In**
   - Change the desired capacity to `1` in the ASG settings.
   - One instance will be terminated; the other continues serving traffic.

### Cleanup Addition

When tearing down, delete the ASG before the Launch Template, and the Launch Template before removing the security groups and VPC resources.

| Step | Resource | Action |
|---|---|---|
| 0a | Auto Scaling Group | Delete `workshop-asg` (this also terminates its instances) |
| 0b | Launch Template | Delete `workshop-lt` |
| Then | Continue with Phase 9 cleanup table | — |

---

*End of runbook.*
