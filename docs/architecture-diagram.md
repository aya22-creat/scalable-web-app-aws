# Manara AWS Architecture

**Project:** Scalable and Highly Available Web Application on AWS  
**Region:** `eu-north-1` (Stockholm)  
**Last verified:** December 17, 2026

This document separates the **currently deployed and tested architecture** from the target components that remain to be implemented. A component must not be treated as deployed merely because it appears in the target design.

## 1. Current deployed architecture

The diagram below reflects the resources and paths verified so far. The Auto Scaling group currently has one healthy EC2 instance. The RDS database is currently Single-AZ.

```mermaid
flowchart TB
    USER[Users / Browser]

    subgraph AWS[AWS Region: eu-north-1]
      IGW[Internet Gateway]

      subgraph VPC[VPC: 10.0.0.0/16]
        subgraph PUBLIC[Public subnets]
          PUB_A[Public subnet A<br/>10.0.0.0/20<br/>eu-north-1a]
          PUB_B[Public subnet B<br/>10.0.16.0/20<br/>eu-north-1b]
          ALB[Internet-facing ALB<br/>manara-web-alb<br/>HTTP :80]
        end

        subgraph APP[Private application subnets]
          APP_A[Private app subnet A<br/>10.0.128.0/20<br/>eu-north-1a]
          APP_B[Private app subnet B<br/>10.0.144.0/20<br/>eu-north-1b]
          ASG[Auto Scaling Group<br/>manara-web-asg<br/>Desired 1 / Min 1 / Max 2]
          EC2[EC2 t3.micro<br/>Amazon Linux 2023<br/>Private IP: 10.0.131.190]
        end

        subgraph DB[Private database subnets]
          DB_A[Private DB subnet A<br/>10.0.32.0/20<br/>eu-north-1a]
          DB_B[Private DB subnet B<br/>10.0.48.0/20<br/>eu-north-1b]
          RDS[(Amazon RDS MySQL 8.4<br/>database-2<br/>Single-AZ: eu-north-1a)]
        end

        EP[Interface VPC Endpoints<br/>ssm / ssmmessages / ec2messages]
        S3EP[S3 Gateway Endpoint]
        SG[Security Groups<br/>ALB → EC2 → RDS]
      end
    end

    USER -->|HTTP :80| IGW
    IGW --> ALB
    PUB_A --- ALB
    PUB_B --- ALB
    ALB -->|HTTP :80| EC2
    ASG -. manages .-> EC2
    APP_A --- EC2
    APP_B --- ASG
    EC2 -->|TCP :3306| RDS
    DB_A --- RDS
    DB_B --- RDS
    EC2 -->|HTTPS :443 private connectivity| EP
    EC2 -. S3 access via route tables .-> S3EP
    SG -. controls traffic .-> ALB
    SG -. controls traffic .-> EC2
    SG -. controls traffic .-> RDS
```

### Verified request and administration paths

1. **Web request:** Browser → Internet Gateway → internet-facing ALB → EC2 target on HTTP port 80.
2. **Database:** EC2 → RDS endpoint on TCP port 3306. A TCP connectivity test succeeded.
3. **Database operations:** MySQL login succeeded; database `manara` and table `project_test` were created; INSERT and SELECT were verified.
4. **Administration:** EC2 is registered as an SSM managed node and Session Manager access is working through the interface VPC endpoints.
5. **S3 private routing:** An S3 Gateway Endpoint exists. Its route-table associations should be checked separately before claiming all private subnets use it.

## 2. Verified deployed resources

| Component | Current state | Verification |
|---|---|---|
| VPC | Deployed: `vpc-02a95845ffa7688c4`, `10.0.0.0/16` | AWS Console |
| Public subnets | Two AZs | AWS Console |
| Private application subnets | Two AZs | AWS Console |
| Private database subnets | Two AZs in DB subnet group | AWS Console |
| Internet Gateway | Attached | AWS Console |
| Public route table | Default route to Internet Gateway | AWS Console |
| Application Load Balancer | Active; HTTP listener on port 80 | Browser test |
| Target group | EC2 target healthy on HTTP port 80 | Target health |
| EC2 Auto Scaling group | One healthy instance; desired 1, min 1, max 2 | AWS Console |
| RDS MySQL | Available; Single-AZ; not publicly accessible | AWS Console |
| SSM interface endpoints | Three endpoints Available; private DNS enabled | AWS Console |
| S3 Gateway Endpoint | Available | AWS Console |
| EC2-to-RDS connectivity | TCP 3306 test succeeded | Python socket test |
| MySQL read/write | Database, table, INSERT and SELECT succeeded | MySQL session |

## 3. Target architecture — not yet deployed

The following items are part of the intended project scope but are **not represented as live resources** in the current diagram:

- NAT Gateway(s) and private-subnet default routes.
- HTTPS listener, TLS certificate, and domain configuration.
- Route 53 alias records.
- CloudFront distribution and static-content cache behavior.
- AWS WAF Web ACL and managed protections.
- RDS Multi-AZ deployment and failover validation.
- EC2 Auto Scaling policies and scale-out/scale-in test.
- CloudWatch alarms and SNS notification test.
- Full Network ACL review and validation.

### Target request paths

1. Dynamic traffic: User → Route 53 → ALB → healthy EC2 target.
2. Static content: User → Route 53 → CloudFront → configured origin.
3. Application data: EC2 → private RDS database.
4. Operations: CloudWatch alarms → SNS notifications; administrators → Session Manager.

These paths describe the target design only and must not be presented as implemented until configured and tested.

## 4. Important architecture limitations

- **Database availability:** The DB subnet group spans two AZs, but the current DB instance is Single-AZ. A multi-AZ subnet group alone does not provide Multi-AZ database failover.
- **Application capacity:** The Auto Scaling group spans two private application subnets, but only one EC2 instance is currently running. Placement across two AZs is configured; simultaneous multi-AZ application capacity has not been demonstrated.
- **Outbound internet:** No NAT Gateway is currently deployed and private route tables have no NAT default route.
- **Transport security:** The ALB listener currently verified is HTTP on port 80. HTTPS/TLS has not been configured or tested.
- **Edge and perimeter services:** CloudFront, Route 53, and AWS WAF have not been deployed or tested.
- **Monitoring:** CloudWatch alarm and SNS end-to-end notification behavior has not yet been verified.

## 5. Next implementation priorities

1. Review and document security group and Network ACL rules.
2. Decide whether NAT egress is required for the application; review its ongoing cost before deployment.
3. Configure HTTPS and domain routing if a domain is available.
4. Implement and test CloudWatch alarms and SNS notifications.
5. Implement the remaining target components (WAF, CloudFront, and Multi-AZ RDS) only after reviewing requirements and cost.
6. Run and document an Auto Scaling activity test.

## 6. Security and cost notes

- Keep RDS private; do not open port 3306 to the public internet.
- Keep EC2 administration through Session Manager rather than public SSH.
- NAT Gateways, interface endpoints, ALB, RDS, WAF, CloudFront, and Route 53 may incur charges. Check current resource usage and pricing before adding or retaining resources.
- Do not commit passwords, access keys, private keys, database credentials, or Terraform state to this repository.
