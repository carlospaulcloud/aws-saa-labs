# Lab 2 AWS IAM Roles & Permissions

- **Lab02-S3ReadOnly:** Permissions that allow s3:ListBucket and s3:GetObject, stricly from a bucket named lab02-demo-bucket.
- **Lab02-EC2-S3Reader-Role:** This is the IAM role that LAB02-S3ReadOnly was assigned to. Trust policy allows ec2.amazonaws.com to assume the role. Permissions policy allows the permissions within that role to be executed.
- **IAM Role vs IAM User:** Using and IAM Role instead of hardcoded user access keys for EC2 is preferred to avoid long term keys whenever possible.
- **Implicit Deny vs Explicit Deny:** Implicit deny is the default that can be overridden by an Allow. This is when there is no deny effect written anywhere. Explicit deny is when the deny effect is written in. This cannot be overridden.