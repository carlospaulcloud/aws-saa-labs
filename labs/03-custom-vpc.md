# AWS Custom VPC Networking & Routing
- **Custom VPC Architecture:** lab03-vpc (10.0.0.0/16) was built with two subnets, (public 10.0.1.0/24 and private 10.0.2.0/24), in separate AZs, with one IGW.
- **Public vs Private Subnet:** Adding 0.0.0.0/0 to the route table and sending it to the IGW is what makes a subnet public. Otherwise it's still private.
- **The NAT Gateway:** The NAT gateway lives inside the public subnet, while the private route table sends 0.0.0.0/0 to it. This was left out of the build to keep a $0 cost guardrail.
- **Cross Subnet Traffic:** Every route table created inside a VPC automatically gets a local route. This allows subnets to talk privately across availability zones.