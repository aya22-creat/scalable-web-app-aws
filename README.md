# Manara — Scalable Web Application on AWS

> **AWS Solutions Architect – Associate project**  
> **Region:** eu-north-1 (Stockholm)  
> **Project status:** Core deployment and the user-confirmed validation checklist are complete. The repository distinguishes the deployed implementation from the broader target architecture.

## 1. Project objective

Design and implement a secure, scalable web application architecture on AWS using a VPC, public and private subnets across two Availability Zones, an internet-facing Application Load Balancer, EC2 Auto Scaling, and a private relational database.

The target solution architecture also documents NAT egress, Multi-AZ database availability, HTTPS, Route 53, CloudFront, AWS WAF, CloudWatch, and SNS. The architecture diagram distinguishes target-design components from resources confirmed as deployed.

## 2. Implemented foundation

| Component | Implementation | Validation |
|---|---|---|
| Region and VPC | eu-north-1, VPC 10.0.0.0/16 | Confirmed |
| Subnets | Public, private application, and private DB subnets across two AZs | Confirmed |
| Internet Gateway | Attached; public route table routes internet traffic to IGW | Confirmed |
| S3 Gateway Endpoint | Endpoint available and route-table associations checked | Confirmed |
| Application Load Balancer | Internet-facing `manara-web-alb`, HTTP listener port 80 | Active; application response tested |
| Target group | `manara-web-tg`, HTTP port 80 | Healthy target |
| EC2 Auto Scaling | `manara-web-asg`, private subnets across two AZs | Configuration and operation reviewed |
| Systems Manager | EC2 role and SSM interface endpoints | Session Manager connection succeeded |
| Amazon RDS | Private MySQL 8.4 instance `database-2`, currently Single-AZ | EC2 connectivity and SQL read/write tested |

## 3. Database validation

From the EC2 instance through Session Manager:

- TCP connectivity to the RDS endpoint on port 3306 succeeded.
- MySQL authentication succeeded.
- Database `manara` and table `project_test` were created.
- INSERT and SELECT operations succeeded.

**Availability note:** The current RDS instance is Single-AZ. A DB subnet group spanning two AZs does not itself provide Multi-AZ failover. See the target architecture for the intended Multi-AZ design.

## 4. Architecture and documentation

- [Architecture notes](docs/architecture.md)
- [Current and target architecture diagrams](docs/architecture-diagram.md)
- [Implementation plan and checklist](docs/implementation-plan.md)
- [Implementation results and test evidence](docs/results.md)

The architecture diagram intentionally separates the current deployment from the target solution design. Do not interpret a target-design component as a live AWS resource unless the implementation evidence confirms it.

## 5. Security and operations

- EC2 instances run in private application subnets without public IP addresses.
- RDS is not publicly accessible.
- Database ingress is restricted to the application security group.
- EC2 administration uses Systems Manager Session Manager rather than public SSH.
- Security Group, Network ACL, scaling, recovery, and monitoring checks are recorded in the implementation results and checklist.

## 6. Cost awareness

This is a learning project, not a claim that every target component is free. NAT Gateways, interface VPC endpoints, ALB, EC2, RDS, Multi-AZ, WAF, CloudFront usage, logs, and public IPv4 addresses can incur charges.

Before adding or retaining resources:
1. Check current AWS pricing for eu-north-1.
2. Review billable resources and ongoing hourly charges.
3. Obtain explicit approval before creating additional paid resources.
4. Preserve project evidence before stopping or deleting lab resources.

## 7. Repository structure

```text
scalable-web-app-aws/
├── README.md
└── docs/
    ├── architecture.md
    ├── architecture-diagram.md
    ├── implementation-plan.md
    └── results.md
```

## 8. References

- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
- [Amazon EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
- [Amazon RDS Multi-AZ deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)
- [AWS Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [AWS WAF](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html)
- [Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)
- [Amazon CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/welcome.html)

## Keywords

AWS, Solutions Architect, VPC, EC2, Application Load Balancer, Auto Scaling, RDS MySQL, Systems Manager, High Availability, Scalability, CloudFront, Route 53, WAF, CloudWatch, SNS
