# Solution Architecture Diagram

**Project:** Manara AWS Solutions Architect – Associate, Project 1  
**Architecture:** Scalable Web Application with ALB and Auto Scaling  
**Status:** Target design; not yet deployed or tested.

This diagram follows the project brief: EC2-based application compute in private subnets across two Availability Zones, an internet-facing ALB, EC2 Auto Scaling, CloudFront caching for static assets, RDS Multi-AZ, Route 53 alias routing to the ALB, NAT Gateways, WAF, Systems Manager, CloudWatch, and SNS.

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

## Request paths

1. **Dynamic application:** Browser → Route 53 application alias → ALB → healthy EC2 target in a private application subnet.
2. **Static assets:** Browser → Route 53 assets alias → CloudFront. Cached objects are returned at the edge; cache misses for `/static/*` are forwarded to the ALB origin.
3. **Database:** EC2 application instances connect privately to the RDS Multi-AZ database.
4. **Operations:** CloudWatch collects metrics/logs and sends configured alarm notifications through SNS. Administrators use Systems Manager Session Manager instead of public SSH.

## Network and security notes

- The ALB is internet-facing and spans the two public subnets.
- EC2 instances are in private application subnets across two AZs and do not receive public IP addresses.
- RDS uses a DB subnet group spanning private database subnets in two AZs and is not publicly accessible.
- NAT Gateway A serves private-subnet outbound traffic in AZ A; NAT Gateway B serves AZ B. This is the more resilient but higher-cost topology.
- Security Groups are stateful and restrict application ingress to the ALB security group and database ingress to the application security group.
- Network ACLs provide subnet-level stateless controls; their rules must allow required request and return traffic.
- The WAF shown is a **Regional Web ACL associated with the ALB**. If WAF is also required at CloudFront, that requires a separate CloudFront-scope Web ACL; the two scopes are not interchangeable.
- Session Manager requires the instances to reach Systems Manager endpoints, through NAT egress or suitable VPC endpoints.

## Design assumptions to confirm before deployment

- The application will expose a static asset path such as `/static/*`; CloudFront caches only that behavior.
- The ALB is the CloudFront origin for static asset cache misses.
- The application and database ports, health-check path, domain names, certificates, scaling thresholds, and WAF rule configuration must be selected during implementation.
- The diagram represents the intended design, not evidence of deployed resources.
