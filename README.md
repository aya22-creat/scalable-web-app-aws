# Scalable and Highly Available Web Application on AWS

> **Manara AWS Solutions Architect – Associate Graduation Project | Project 1**
>
> Status: **Architecture and documentation baseline** — AWS deployment and validation are not yet completed.

## 1. Project Overview

This project designs a production-oriented web application architecture on AWS. The solution is intended to remain available during an Availability Zone failure and to scale its compute capacity as application traffic changes.

The application runs on Amazon EC2 instances in private subnets. An internet-facing Application Load Balancer (ALB) distributes incoming HTTP/HTTPS requests across instances in multiple Availability Zones. Amazon EC2 Auto Scaling adjusts the number of instances based on demand. Amazon RDS Multi-AZ provides a managed relational database with automatic failover support.

CloudFront is used as the edge entry point for content delivery, while AWS WAF adds web-layer protection. Route 53 provides DNS routing. AWS Systems Manager Session Manager is the preferred administrative access path to EC2 instances, avoiding inbound SSH exposure.

## 2. Goals and Requirements

### Functional / architecture goals

- Serve application traffic through a public entry point.
- Distribute requests across multiple healthy application instances.
- Scale application capacity according to demand.
- Keep application compute instances in private subnets.
- Run the application across at least two Availability Zones.
- Use a Multi-AZ relational database deployment.
- Monitor infrastructure and notify operators about important alarms.

### Non-functional requirements

| Requirement | Design response |
|---|---|
| High availability | Resources distributed across two Availability Zones |
| Elasticity | EC2 Auto Scaling with target tracking |
| Fault tolerance | ALB health checks and Multi-AZ database failover |
| Network isolation | Public, private application, and private database subnets |
| Security | WAF, Security Groups, IAM least privilege, private compute |
| Operations | Systems Manager, CloudWatch alarms, SNS notifications |
| Performance | CloudFront caching for suitable static assets |

## 3. Solution Architecture

The diagram below represents the **target design**, not proof of a deployed environment. The standalone diagram and its detailed network/security notes are available in [`docs/architecture-diagram.md`](docs/architecture-diagram.md).

```mermaid
flowchart TB
    U[Users / Browsers]

    R53A[Route 53<br/>app.example.com<br/>Alias to ALB]
    R53S[Route 53<br/>assets.example.com<br/>Alias to CloudFront]
    CF[CloudFront Distribution<br/>Cache behavior: /static/*]
    WAF[AWS WAF<br/>Regional Web ACL<br/>OWASP managed rules]
    ALB[Application Load Balancer<br/>HTTPS Listener + Target Group]

    U -->|Dynamic application requests| R53A
    R53A --> ALB
    U -->|Static asset requests| R53S
    R53S --> CF
    CF -->|Cache miss: /static/*| ALB

    subgraph REGION[AWS Region]
      subgraph VPC[VPC]
        IGW[Internet Gateway]

        subgraph PUBLIC[Public subnets]
          subgraph AZA[Availability Zone A]
            PUBA[Public Subnet A]
            NATA[NAT Gateway A]
          end
          subgraph AZB[Availability Zone B]
            PUBB[Public Subnet B]
            NATB[NAT Gateway B]
          end
        end

        subgraph PRIVATEAPP[Private application subnets]
          APPA[Private App Subnet A]
          APPB[Private App Subnet B]
          ASG[EC2 Auto Scaling Group<br/>Launch Template + Target Tracking]
          ECA[EC2 Application Instance A]
          ECB[EC2 Application Instance B]
        end

        subgraph PRIVATEDB[Private database subnets]
          DBA[Private DB Subnet A]
          DBB[Private DB Subnet B]
          RDS[(Amazon RDS Multi-AZ<br/>Primary + Standby)]
        end

        SG[Security Groups + Network ACLs]
      end

      SSM[AWS Systems Manager<br/>Session Manager]
      CW[Amazon CloudWatch<br/>Metrics / Logs / Alarms]
      SNS[Amazon SNS<br/>Alarm Notifications]
    end

    IGW --- PUBA
    IGW --- PUBB
    PUBA --- ALB
    PUBB --- ALB

    ALB -->|Forward to healthy targets| ECA
    ALB -->|Forward to healthy targets| ECB
    ASG -. manages .-> ECA
    ASG -. manages .-> ECB

    APPA --- ECA
    APPB --- ECB
    NATA -. outbound only .-> ECA
    NATB -. outbound only .-> ECB

    ECA -->|Database connection| RDS
    ECB -->|Database connection| RDS
    DBA --- RDS
    DBB --- RDS

    WAF -. protects .-> ALB
    SG -. controls traffic .-> ALB
    SG -. controls traffic .-> ECA
    SG -. controls traffic .-> ECB
    SG -. controls traffic .-> RDS

    ECA --> CW
    ECB --> CW
    ALB --> CW
    CW --> SNS
    SSM -. secure administration .-> ECA
    SSM -. secure administration .-> ECB
```

### Traffic flow

1. Dynamic application requests use the Route 53 application alias, which points to the ALB as specified in the project brief.
2. Static asset requests use a separate Route 53 alias to CloudFront; CloudFront caches the `/static/*` behavior and forwards cache misses to the ALB origin.
3. The Regional AWS WAF Web ACL protects the ALB; a separate CloudFront-scope Web ACL would be required if CloudFront itself is also protected by WAF.
4. The ALB forwards dynamic requests and static-asset cache misses to healthy EC2 targets in private application subnets.
5. The application accesses RDS through private network connectivity.
6. CloudWatch collects metrics and logs; configured alarms can notify operators through SNS.

> **Implementation note:** WAF association depends on the protected resource. A CloudFront distribution uses a WAF web ACL with CloudFront scope; an ALB uses a regional web ACL. The final implementation will document the selected association and avoid implying that one web ACL can be attached indiscriminately to both.

## 4. AWS Services and Responsibilities

| Service | Responsibility |
|---|---|
| Amazon VPC | Isolated network boundary |
| Public subnets | ALB and NAT Gateway placement |
| Private application subnets | EC2 application instances |
| Private database subnets | RDS DB subnet group |
| Internet Gateway | Internet connectivity for public subnets |
| NAT Gateway | Outbound internet access for private application instances when required |
| Security Groups | Stateful traffic filtering at resource level |
| Network ACLs | Subnet-level stateless traffic filtering |
| Amazon EC2 | Application compute |
| EC2 Launch Template | Reproducible instance configuration |
| EC2 Auto Scaling | Adjusts instance capacity |
| Application Load Balancer | Layer 7 request distribution and health checks |
| Amazon RDS Multi-AZ | Managed relational database with standby failover |
| Amazon CloudFront | Edge delivery and static content caching |
| Amazon Route 53 | DNS and alias routing |
| AWS WAF | Web request filtering and managed protections |
| AWS Systems Manager | Secure instance administration using Session Manager |
| Amazon CloudWatch | Metrics, logs, dashboards, and alarms |
| Amazon SNS | Alarm notifications |

## 5. Network and Security Design

- Place the ALB in public subnets in at least two Availability Zones.
- Place EC2 instances in private application subnets; do not assign public IP addresses.
- Place RDS in private database subnets using a DB subnet group spanning multiple AZs.
- Allow inbound application traffic to EC2 only from the ALB security group.
- Allow database traffic only from the application security group and only on the selected database port.
- Do not expose the database publicly.
- Use IAM roles for EC2 instead of long-lived access keys.
- Use Systems Manager Session Manager for administration; do not open SSH to the internet.
- Encrypt EBS volumes and RDS storage. Use TLS for application-to-database connections where supported.
- Store application secrets in AWS Secrets Manager or Systems Manager Parameter Store, not in source control.
- Enable CloudTrail for account/API activity auditing.

## 6. High Availability and Scaling Decisions

### Availability Zones

The application tier is distributed across two Availability Zones. If one application instance or one AZ becomes unhealthy, the ALB can route traffic to healthy targets in the other AZ, while Auto Scaling replaces unhealthy capacity.

### Auto Scaling

A target-tracking policy will be configured using a metric such as average CPU utilization. The target value and minimum/maximum capacity will be selected during implementation and load testing rather than guessed in advance.

### Database

RDS Multi-AZ is selected for availability and managed failover. A Multi-AZ DB deployment is not the same as a read-scaling architecture; read replicas are a separate design choice if read throughput becomes a requirement.

## 7. Repository Structure

```text
scalable-web-app-aws/
├── README.md
├── .gitignore
└── docs/
    ├── architecture.md
    └── implementation-plan.md
```

## 8. Implementation Plan

1. Requirements, IP/CIDR plan, and architecture review.
2. Create VPC, public/private subnets, route tables, Internet Gateway, and NAT.
3. Configure Security Groups and network access.
4. Create the EC2 Launch Template and application bootstrap.
5. Create the ALB, target group, health checks, and Auto Scaling Group.
6. Create the RDS Multi-AZ instance and connect the application securely.
7. Configure CloudFront, Route 53, and WAF.
8. Configure Systems Manager, CloudWatch alarms, dashboards, and SNS.
9. Validate scaling, health checks, and failure scenarios.
10. Document results, cost controls, and cleanup.

Detailed checklist: [`docs/implementation-plan.md`](docs/implementation-plan.md)

## 9. Validation Plan

The final report will record actual test evidence for:

- ALB target health and application response.
- EC2 replacement after terminating an instance.
- Scale-out and scale-in behavior under controlled load.
- Application behavior when one AZ's application capacity is unavailable.
- RDS failover behavior, where safely testable.
- WAF rule behavior using approved test requests.
- CloudWatch alarm delivery through SNS.
- Confirmation that EC2 and RDS are not publicly reachable.

No test should be marked as passed until it has actually been executed and its evidence recorded.

## 10. Cost and Cleanup

This architecture includes billable resources. NAT Gateways, ALB, EC2, RDS Multi-AZ, CloudFront requests/data transfer, WAF rules, logs, and public IPv4 addresses can incur charges.

Before deployment:
- Estimate cost in AWS Pricing Calculator for the selected Region and expected usage.
- Use the smallest suitable non-production instance/database sizes.
- Set AWS Budgets and billing alerts.
- Avoid leaving resources running after a lab.
- Delete resources in dependency-aware order after capturing evidence.

**Important:** Free Tier eligibility and pricing vary by service, account, Region, and date. Do not assume this complete architecture is free.

## 11. Deployment Status

| Component | Status |
|---|---|
| Requirements baseline | Documented |
| Target architecture | Documented |
| AWS infrastructure | Not deployed |
| Application deployment | Not deployed |
| Scaling / failover tests | Not run |
| Live URL / demo video | Not available yet |

This status will be updated only after each implementation and test is completed.

## 12. References

- Manara AWS Solutions Architect – Associate graduation project brief, Project 1 (course-provided document).
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [Amazon VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
- [Amazon EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
- [Amazon RDS Multi-AZ deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)
- [AWS Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [AWS WAF](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html)
- [Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)

## Keywords

`AWS` `Solutions Architect` `VPC` `EC2` `ALB` `Auto Scaling` `RDS Multi-AZ` `CloudFront` `Route 53` `WAF` `Systems Manager` `CloudWatch` `High Availability` `Fault Tolerance` `Scalability`
