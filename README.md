# AWS SAA-C03 Hands-On Labs

Hands-on AWS infrastructure labs, security configurations, and troubleshooting notes built while preparing for the AWS Solutions Architect – Associate (SAA-C03) certification.

## Lab Index

| Lab | Topic | Key Focus | Notes |
| :--- | :--- | :--- | :--- |
| 01 | Account Lockdown & Cost Guardrails | MFA, AWS Project IAM model, Billing guardrails | [01-account-lockdown.md](labs/01-account-lockdown.md) |
| 02 | IAM Fundamentals | Least-privilege JSON policy, EC2 Role, Trust vs. Permissions | [02-iam-fundamentals.md](labs/02-iam-fundamentals.md) |
| 03 | Custom VPC Networking | CIDR blocks, public/private subnets, IGW, Route Tables, NAT architecture | [03-custom-vpc.md](labs/03-custom-vpc.md) |
| 04 | EC2 Deployment & Hardening | Amazon Linux 2023, Security Groups vs. NACLs, User Data, IAM Instance Profile, SSH hygiene | [04-ec2-hardening.md](labs/04-ec2-hardening.md) |
| 05 | High-Availability Web Tier | Multi-AZ ALB, Target Group, Launch Template, Auto Scaling Group, SG chaining, ELB health checks | [05-ha-web-tier.md](labs/05-ha-web-tier.md) |
| 06 | S3 Storage & Security | Private S3 bucket, Block Public Access, Versioning & Delete Markers, HTTPS-only JSON Bucket Policy, Lifecycle rules | [06-s3-storage-security.md](labs/06-s3-storage-security.md) |
| 07 | Managed Storage & Databases | EBS (gp3/XFS/Snapshots), private RDS MySQL + SG chaining, DynamoDB + EC2 IAM Role CLI | [07-managed-storage-databases.md](labs/07-managed-storage-databases.md) |
| 08 | Decoupled & Monitored Architectures | SQS Standard queue, Python 3.12 Lambda + IAM Execution Role, CloudWatch Logs/Alarms, SNS email alerts | [08-decoupled-monitored-architecture.md](labs/08-decoupled-monitored-architecture.md) |