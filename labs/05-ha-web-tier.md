# Lab 05: High-Availability Web Tier (ALB + Auto Scaling Group)
- **VPC Expansion:** Added lab03-public-subnet-2 (10.0.3.0/24 in AZ b), attached to lab03-public-rt, with auto assign public IPv4 enabled on both public subnets so User Data can pull packages.
- **Multi-AZ Architecture:** lab05-alb -> lab05-tg -> lab05-asg (Desired 2, Min 2, Max 4) stamped from lab05-web-lt. Would go with NLB for raw TCP or static IPs if they are required for compatability. 
- **Security Group Chaining:** lab05-alb-sg inbound 80 from 0.0.0.0/0 and outbound 80 to lab05-web-sg. lab05-web-sg 80 inbound from lab05-alb-sg.
- **Health Checks & Self Healing:** ELB health checks to catch crashed nginx processes, with a one time 180s health check grace period on initial launch. 
- **Troubleshooting & Cleanup:** Request timed out error repeatedly occuring in both AZs. Problem identified as Custom TCP defaulting to port 0 on lab05-alb-sg outbound, causing request timed out until fixed.