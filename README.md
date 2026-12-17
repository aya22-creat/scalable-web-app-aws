# Manara — Scalable Web Application on AWS

> **AWS Solutions Architect – Associate project**  
> **Region:** eu-north-1 (Stockholm)  
> **Deployment status:** Core network, ALB, EC2 Auto Scaling group, Systems Manager access, and a private MySQL RDS instance are deployed and partially validated. Several target-architecture components remain outstanding.

## 1. Project objective

Build and validate a secure, scalable web application on AWS using a VPC, public and private subnets across two Availability Zones, an internet-facing Application Load Balancer, EC2 Auto Scaling, and a private relational database.

The target design also includes higher-availability database deployment, edge caching, web application protection, DNS, monitoring, and notifications. These are tracked separately from what is currently deployed.

## 2. Current deployment

| Component | Current implementation | Validation |
|---|---|---|
| Region and VPC | eu-north-1, VPC 10.0.0.0/16 | Confirmed in AWS Console |
| Subnets | Public, private application, and private DB subnets across two AZs | Confirmed in AWS Console |
| Internet Gateway | Attached; public route table has default route to IGW | Confirmed in AWS Console |
| Application Load Balancer | Internet-facing manara-web-alb, HTTP listener on port 80 | Active; browser request succeeded |
| Target group | manara-web-tg, HTTP port 80 | EC2 target healthy |
| EC2 Auto Scaling | manara-web-asg, private subnets, desired 1 / min 1 / max 2 | One healthy instance; scaling policy behavior not yet tested |
| Systems Manager | EC2 role and SSM interface endpoints | Session Manager connection succeeded |
| S3 VPC Endpoint | S3 Gateway Endpoint exists | Endpoint Available; route-table associations should be verified |
| Amazon RDS | Private MySQL 8.4 instance database-2, Single-AZ | EC2 connectivity and SQL read/write test succeeded |

### Database test evidence

From the EC2 instance through Session Manager:

- TCP connection to the RDS endpoint on port 3306 succeeded.
- MySQL authentication succeeded.
- Database manara was created.
- Table project_test was created.
- A sample record was inserted and retrieved using SELECT.

The database is currently **Single-AZ**, not Multi-AZ. The DB subnet group spans two AZs, but that alone does not provide database failover.

## 3. Current architecture

See docs/architecture-diagram.md for the Mermaid diagrams showing the deployed topology separately from the target design.

Current request path:

~~~text
User / Browser
      |
      v
Internet Gateway
      |
      v
Internet-facing Application Load Balancer
      |
      | HTTP :80
      v
EC2 instance in private application subnet
      |
      | MySQL :3306
      v
Private Amazon RDS for MySQL (Single-AZ)
~~~

Administrative access uses AWS Systems Manager Session Manager through VPC interface endpoints. EC2 has no public IP address.

## 4. Remaining work

These target components have not yet been deployed or fully validated:

- NAT Gateway and private-subnet outbound routing, if required.
- Auto Scaling target-tracking policy and scale-out/scale-in tests.
- RDS Multi-AZ deployment and failover validation.
- HTTPS listener and TLS certificate.
- Route 53 DNS records.
- CloudFront distribution and safe static-content cache behavior.
- AWS WAF Web ACL and managed protections.
- CloudWatch alarms/dashboard and SNS notification test.
- Full Network ACL review and CloudTrail verification.
- Final security, availability, and cost review.

Do not interpret the target architecture as proof that these components are live. See docs/results.md for the implementation evidence and exact status.

## 5. Security decisions

- EC2 instances are deployed in private application subnets without public IP addresses.
- RDS is not publicly accessible.
- Database access is restricted to the application security group.
- EC2 administration uses Session Manager rather than public SSH.
- Do not store passwords, access keys, private keys, or database credentials in this repository.
- Review Security Groups and Network ACLs before calling the network security validation complete.

## 6. Cost awareness

This is a learning environment, not a claim that the complete target architecture is free. NAT Gateways, interface VPC endpoints, ALB, EC2, RDS, Multi-AZ, WAF, CloudFront usage, logs, and public IPv4 addresses can incur charges.

Before adding resources:
1. Check the current AWS pricing for the selected Region.
2. Review existing billable resources and their ongoing hourly charges.
3. Get explicit approval before creating additional paid resources.
4. Stop or delete lab resources when they are no longer needed, after preserving evidence.

## 7. Repository structure

~~~text
scalable-web-app-aws/
├── README.md
└── docs/
    ├── architecture.md
    ├── architecture-diagram.md
    ├── implementation-plan.md
    └── results.md
~~~

## 8. References

- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
- [Amazon EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
- [Amazon RDS Multi-AZ deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)
- [AWS Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [AWS WAF](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html)
- [Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)

## Keywords

AWS, Solutions Architect, VPC, EC2, ALB, Auto Scaling, RDS MySQL, Systems Manager, High Availability, Scalability, CloudFront, Route 53, WAF, CloudWatch, SNS
