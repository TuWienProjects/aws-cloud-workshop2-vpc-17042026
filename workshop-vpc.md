# Workshop Notes: Build Website on AWS

This document is a reusable runbook for the AWS 101 workshop lab. It keeps the original flow but reorganizes it into clear setup, execution, verification, and cleanup steps so the workshop can be repeated later without re-reading the raw console walk-through.

## Workshop Overview

The lab builds a simple web application stack on AWS using these services:

- Amazon VPC
- Security Groups
- IAM Role and Instance Profile
- Amazon EC2
- AWS Systems Manager Session Manager
- Application Load Balancer
- Amazon S3
- Optional Auto Scaling challenge

The lab is designed for learning core AWS building blocks, not for production hardening. Where the workshop uses simplified choices such as HTTP instead of HTTPS, that is noted explicitly.

## Key Terms

Use this short reference if you are new to AWS:

- Amazon VPC: your private network inside AWS where you place resources.
- Subnet: a smaller network segment inside a VPC.
- Availability Zone: a physically separate location within a Region.
- Route table: rules that decide where network traffic goes.
- Internet Gateway: the component that lets public subnet traffic reach the Internet.
- NAT gateway: a managed service that lets private subnet resources make outbound Internet requests without being directly reachable from the Internet.
- VPC endpoint: private access to an AWS service without using the public Internet.
- Security group: a stateful firewall that controls inbound and outbound traffic for AWS resources.
- IAM role: a temporary identity that AWS services can assume to get permissions.
- EC2: Amazon Elastic Compute Cloud, AWS virtual servers that run your applications.
- Session Manager: a Systems Manager feature that lets you connect to instances without SSH.
- Load balancer: a service that spreads incoming traffic across targets such as EC2 instances.
- Target group: the set of resources a load balancer sends traffic to.
- S3: Amazon Simple Storage Service, object storage for files and static content.
- Auto Scaling group: a group of EC2 instances that can grow or shrink based on demand or health.

## Environment And Naming

Use the following baseline environment for the workshop:

- Region: us-east-1
- VPC name: project-vpc
- Public subnets: project-subnet-public1, project-subnet-public2
- Private subnet for the EC2 instance: project-subnet-private1-us-east-1a
- EC2 instance name: mywebserver
- Load balancer name: WebServerLoadBalancer
- Target group name: WebServerTargetGroup
- IAM role / instance profile: WebServerInstanceProfile
- Security groups:
  - Load Balancer Security Group
  - Web Server Security Group

## Execution Flow

Complete the lab in this order:

1. Set up the VPC and networking.
2. Create the two security groups.
3. Create the IAM role for Systems Manager.
4. Launch the EC2 instance in the private subnet.
5. Connect to the instance with Session Manager.
6. Create and attach the Application Load Balancer.
7. Test the website through the load balancer.
8. Configure S3 integration from the website.
9. Optionally work through the Auto Scaling challenge.
10. Clean up all resources.

## Step 1: Set Up Networking (VPC)

### Goal

Create a VPC with public and private subnets across two Availability Zones. A VPC is your private network boundary in AWS, and the subnets let you separate public-facing traffic from internal-only resources.

### Required Settings

| Setting | Value |
| --- | --- |
| VPC setup mode | VPC and more |
| Availability Zones | 2 |
| NAT gateways | 1 per AZ |
| Public subnets | Enabled |
| Private subnets | Enabled |
| VPC endpoints | Include S3 Gateway |

### Steps

1. Open the VPC service in the AWS console.
2. Choose Create VPC.
3. Select VPC and more.
4. Review the preview carefully before creating anything.
5. Confirm the public subnets route through an Internet Gateway.
6. Confirm the private subnets use a VPC Endpoint for storage access.
7. Set NAT gateways to 1 per AZ.
8. Make sure the S3 Gateway endpoint is included.
9. Create the VPC.

### Validation

- Public subnets can reach the Internet.
- Private subnets do not have direct Internet access.
- NAT gateways appear in the preview and introduce cost.
- The VPC endpoint for S3 is present.

### Common Pitfalls

- Do not leave NAT gateways set to the default if the lab expects 1 per AZ.
- Do not skip the S3 Gateway endpoint.
- Verify the preview before clicking Create VPC.

### Knowledge Check

1. What is an Availability Zone and why use more than one?
2. What is the benefit of creating two NAT gateways?
3. What is the maximum number of subnets in an Amazon VPC?
4. When migrating on-premises servers to AWS, what should you consider when choosing subnet CIDR blocks?

## Step 2: Create Security Groups

### Goal

Create one security group for the public-facing load balancer and one for the private EC2 web server. A security group is a stateful firewall, so it decides which traffic is allowed in or out.

### Security Group 1: Load Balancer Security Group

| Setting | Value |
| --- | --- |
| Security group name | Load Balancer Security Group |
| Description | External Access |
| VPC | project-vpc |

Inbound rule:

| Type | Protocol | Port | Source | Description |
| --- | --- | --- | --- | --- |
| HTTP | TCP | 80 | Anywhere-IPv4 | Allow HTTP inbound from Internet |

Tag:

| Key | Value |
| --- | --- |
| Name | LoadBalancerSecurityGroup |

### Security Group 2: Web Server Security Group

| Setting | Value |
| --- | --- |
| Security group name | Web Server Security Group |
| Description | Web Server Access |
| VPC | project-vpc |

Inbound rule:

| Type | Protocol | Port | Source | Description |
| --- | --- | --- | --- | --- |
| HTTP | TCP | 80 | Load Balancer Security Group | Allow HTTP inbound from Load Balancer |

Tag:

| Key | Value |
| --- | --- |
| Name | WebServerSecurityGroup |

### Steps

1. Open the Security Groups page in EC2.
2. Create the Load Balancer Security Group first.
3. Make sure the VPC is project-vpc.
4. Add the HTTP inbound rule on port 80.
5. Add the Name tag.
6. Create the Web Server Security Group next.
7. Use the Load Balancer Security Group as the source for the inbound rule.
8. Add the Name tag.
9. Confirm both groups exist.

### Validation

- Two security groups exist in the correct VPC.
- The load balancer group allows inbound HTTP from the Internet.
- The web server group allows inbound HTTP only from the load balancer security group.
- Outbound rules remain unchanged and allow all outbound traffic.

### Common Pitfalls

- Selecting the wrong VPC is the most common mistake.
- Add the rule under Inbound, not Outbound.
- When referencing the source group, type sg and choose the existing security group.

### Knowledge Check

1. What are the default inbound and outbound rules when creating a new security group?
2. Why is it not recommended to use HTTP for a production web server?
3. Can a security group have multiple inbound and outbound rules?
4. What types of AWS resources can be protected by security groups?

## Step 3: Create the IAM Role

### Goal

Create an IAM role that allows the EC2 instance to use AWS Systems Manager for administration and access AWS resources with least privilege. An IAM role is a permission set that AWS services can assume temporarily.

### Required Settings

| Setting | Value |
| --- | --- |
| Role type | AWS service |
| Trusted service | EC2 |
| Use case | EC2 Role for AWS Systems Manager |
| Attached policy | AmazonSSMManagedInstanceCore |
| Role name | WebServerInstanceProfile |

### Steps

1. Open IAM and go to Roles.
2. Click Create role.
3. Select AWS service.
4. Select EC2 as the trusted service.
5. Choose EC2 Role for AWS Systems Manager.
6. Confirm AmazonSSMManagedInstanceCore is attached.
7. Name the role WebServerInstanceProfile.
8. Create the role.

### Validation

- The role exists and is named correctly.
- The role includes AmazonSSMManagedInstanceCore.
- The role is available to use as an EC2 instance profile.

### Common Pitfalls

- Do not confuse the IAM role with the instance profile name used in EC2.
- Review the managed policy before accepting it.

### Knowledge Check

1. What is the difference between an IAM role and an IAM permission?
2. Should you always use AWS managed policies to secure resources?
3. What are the key benefits of using AWS Systems Manager to manage the web server instance?
4. What security principle does this IAM setup aim to follow?

## Step 4: Launch the EC2 Instance

### Goal

Launch the web server instance into the private subnet with the correct security group, IAM role, and bootstrap script. EC2 is AWS's virtual server service, so this step gives you the machine that runs the workshop website.

### Required Settings

| Setting | Value |
| --- | --- |
| Instance name | mywebserver |
| AMI | Amazon Linux 2023, 64-bit x86 |
| Instance type | t2.micro or similar small instance |
| Key pair | Proceed without a key pair |
| VPC | project-vpc |
| Subnet | project-subnet-private1-us-east-1a |
| Security group | Web Server Security Group |
| IAM instance profile | WebServerInstanceProfile |

### User Data

Use the workshop bootstrap script exactly as provided in the lab source. It should:

- Update packages
- Install the Session Manager agent
- Install and start Apache, PHP, and supporting packages
- Download the AWS SDK for PHP
- Fetch the lab web content into /var/www/html
- Update existing packages again at the end

### Steps

1. Open EC2 and click Launch instance.
2. Name the instance mywebserver.
3. Select Amazon Linux 2023 x86.
4. Choose t2.micro or another small instance size if t2.micro is unavailable.
5. Proceed without a key pair.
6. Edit network settings and select the private subnet.
7. Attach the Web Server Security Group.
8. Expand Advanced details and choose WebServerInstanceProfile.
9. Paste the full user data script.
10. Launch the instance.
11. Wait for 2/2 status checks to pass.

### Validation

- Instance is running.
- Status checks pass.
- The instance has only a private IP address.
- The user data has completed successfully.

### Common Pitfalls

- Do not place the instance in a public subnet.
- Do not use the wrong security group.
- If the user data is copied from the console, make sure line numbers are not included.
- If t2.micro is unavailable, use another small instance type and note the difference.

### Knowledge Check

1. Approximately how many Amazon EC2 instance types are available?
2. What is a key pair and why do we need it?
3. What is the purpose of user data for EC2 instances?

## Step 5: Administer the Web Server With Session Manager

### Goal

Connect to the private EC2 instance without exposing SSH to the Internet. Session Manager lets you administer the server securely through AWS rather than opening port 22.

### Steps

1. Open the EC2 instance details page.
2. Confirm the instance has only a private IP address.
3. Click Connect.
4. Choose the Session Manager tab.
5. Click Connect.
6. Run the provided commands to display the private IPv4 address and public IPv4 address.

### Validation

- The session opens successfully in the browser.
- The private IP matches the instance you selected.
- The public IP shown is from the NAT gateway path, not from a public EC2 address.

### Notes

- If the command that shows the private IP fails on a different instance type, run only the second command to check the public IP.
- Session Manager is the preferred administration path here because it avoids direct SSH exposure.

### Knowledge Check

1. How does Session Manager compare to traditional SSH access?
2. Does Session Manager require the AWS Systems Manager Agent?
3. Can Session Manager connect to Windows servers?
4. What is the cost model for Session Manager?

## Step 6: Create the Application Load Balancer

### Goal

Place an internet-facing ALB in front of the private EC2 instance so users can reach the site by browser. A load balancer accepts incoming requests and forwards them to healthy targets, which keeps the app endpoint stable.

### Required Settings

| Setting | Value |
| --- | --- |
| Load balancer name | WebServerLoadBalancer |
| Scheme | Internet-facing |
| IP address type | IPv4 |
| VPC | project-vpc |
| Availability Zone 1 | project-subnet-public1 |
| Availability Zone 2 | project-subnet-public2 |
| Security group | Load Balancer Security Group |
| Listener | HTTP : 80 |
| Target group name | WebServerTargetGroup |
| Target type | Instances |
| Target group protocol | HTTP |
| Target group port | 80 |
| Target group path | / |

### Steps

1. Open EC2 and go to Load Balancers.
2. Create an Application Load Balancer.
3. Enter the load balancer settings above.
4. Replace the default security group with Load Balancer Security Group.
5. Keep the HTTP listener on port 80.
6. Create the target group in the new tab.
7. Register the mywebserver instance as a target.
8. Return to the load balancer tab and attach the new target group.
9. Create the load balancer.

### Validation

- The load balancer state becomes Active.
- The target group shows one healthy target.
- The target group is linked to the mywebserver instance.

### Common Pitfalls

- Keep the load balancer tab open while creating the target group.
- Do not forget to update the listener to use the new target group.
- If the browser prepends https:// to the DNS name, switch to http:// because this workshop uses port 80.

### Knowledge Check

1. What are the key differences between an Application Load Balancer and a Network Load Balancer?
2. Why is it important to associate a security group with the ALB and with the EC2 instance?
3. What is the purpose of defining a target group?
4. What AWS service can add protection against web application attacks?

## Step 7: Test the Web Server

### Goal

Confirm the website is reachable through the load balancer and that the private instance can still reach external services through the NAT gateway. This validates both the public entry point and the private outbound path.

### Steps

1. Wait for the ALB to become Active.
2. Open the target group and confirm the instance is healthy.
3. Copy the ALB DNS name.
4. Open it in a new browser tab using http:// if needed.
5. Verify the website loads.
6. Use the website's API test section to confirm the instance can reach the Internet through NAT.

### Validation

- The website loads from the ALB DNS name.
- The target group shows a healthy instance.
- API tests from the web app succeed.

### Notes

- Allow a few minutes for provisioning and health checks.
- The architecture is intentionally simple and includes single points of failure for learning purposes.

## Step 8: Configure S3 Storage

### Goal

Create an S3 bucket and upload the files required by the web application. S3 is AWS object storage, which is where you keep files that the app can read or serve.

### Required Settings

| Setting | Value |
| --- | --- |
| Bucket name | Globally unique name chosen by you |
| Region | us-east-1 |
| Other bucket settings | Default |

### Steps

1. Open Amazon S3.
2. Create a bucket with a unique name.
3. Keep the default settings.
4. Download and unzip the lab files locally.
5. Open the bucket and upload the extracted files.
6. Return to the web application and enter the bucket name and region.
7. Use the Browse function in the application.
8. If an error appears, investigate the bucket configuration and retry.
9. Return to the site and verify the S3 object browser works.

### Validation

- The bucket exists and contains the uploaded files.
- The website can read the bucket contents.
- The application's S3 browser works from the load-balanced site.

### Common Pitfalls

- Bucket names must be globally unique.
- The region entered in the app must match the bucket region.
- Some browser or upload issues are caused by missing extracted files.

### Knowledge Check

1. Are S3 buckets publicly accessible by default?
2. What is the default encryption setting for new S3 buckets?
3. Is AmazonS3ReadOnlyAccess the best approach for securing EC2 access to the bucket?
4. What storage tiers are available in S3, and when would you choose each one?

## Step 9: Optional Auto Scaling Challenge

### Goal

Replace the single-instance design with an Auto Scaling group to improve resilience and scaling behavior. Auto Scaling groups add or replace EC2 instances automatically so the app can handle growth and failures better.

### Notes

- This section is presented as a challenge rather than a fully scripted walkthrough.
- Reuse the same launch configuration ideas from the EC2 step.
- Pay attention to health checks, target group registration, and instance refresh behavior.

### Reflection Questions

1. How does this improve application reliability?
2. What would make scaling more efficient?
3. How would you handle application updates in this setup?

## Troubleshooting Guide

If the workshop does not behave as expected, check the following first:

- Region is us-east-1.
- The EC2 instance is in the private subnet.
- The web server security group allows traffic only from the load balancer security group.
- The IAM role is attached to the EC2 instance profile.
- The ALB target group is healthy.
- The S3 bucket name and region match the website form.
- NAT gateway and VPC endpoint settings match the VPC step.

## Cleanup

Remove resources in reverse order to avoid orphaned charges:

1. Delete the Auto Scaling group if you created it.
2. Delete the Application Load Balancer and target group.
3. Terminate the EC2 instance.
4. Delete the IAM role or detach it if you want to reuse it.
5. Delete the security groups.
6. Delete the S3 bucket and its contents.
7. Delete the VPC and related networking components if you no longer need the lab environment.

## Workshop Summary

By the end of this workshop, you should have a complete reference architecture for a simple AWS-hosted web application. The main learning outcomes are:

- Build isolated networking with public and private subnets.
- Restrict access with security groups.
- Use IAM roles instead of static credentials on EC2.
- Launch and manage an instance in a private subnet.
- Administer the instance with Session Manager.
- Place an Application Load Balancer in front of the app.
- Connect the app to S3 storage.
- Understand how Auto Scaling improves resilience.
