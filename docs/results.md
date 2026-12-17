# Implementation Results & Test Evidence

This document records the resources actually deployed and tests actually executed for the Manara scalable AWS web application.

> **Accuracy rule:** A test is marked Passed only after it has been executed and the expected result was observed. Planned or unexecuted checks remain Not Tested.

## Status legend

- **Passed** — implemented and verified.
- **In Progress** — partially implemented or awaiting further verification.
- **Not Tested** — not implemented or no test evidence has been collected.
- **Not Applicable** — not part of the current deployment.

## 1. VPC and Networking

| Item | Actual configuration / result | Status | Evidence |
|---|---|---|---|
| VPC | `manara-scalable-vpc-vpc`, CIDR `10.0.0.0/16`, `vpc-02a95845ffa7688c4`, region `eu-north-1` | Passed | AWS Console |
| Public subnet A | `10.0.0.0/20`, AZ `eu-north-1a` | Passed | AWS Console |
| Public subnet B | `10.0.16.0/20`, AZ `eu-north-1b` | Passed | AWS Console |
| Private application subnet A | `10.0.128.0/20`, AZ `eu-north-1a` | Passed | AWS Console |
| Private application subnet B | `10.0.144.0/20`, AZ `eu-north-1b` | Passed | AWS Console |
| Private database subnet A | `10.0.32.0/20`, AZ `eu-north-1a` | Passed | DB subnet group |
| Private database subnet B | `10.0.48.0/20`, AZ `eu-north-1b` | Passed | DB subnet group |
| Internet Gateway | Attached: `igw-030370d86a80c7683` | Passed | AWS Console |
| Public route table | Default route `0.0.0.0/0` to Internet Gateway | Passed | AWS Console |
| Private route tables | Local VPC routes; no NAT default route currently configured | In Progress | AWS Console |
| S3 Gateway Endpoint | `vpce-0033ae21a7f7f3756`, Available; route table associations checked and confirmed correct | Passed | AWS Console |
| SSM interface endpoints | `ssm`, `ssmmessages`, and `ec2messages` endpoints are Available with private DNS enabled | Passed | AWS Console |

### Networking notes

- VPC DNS resolution and DNS hostnames are enabled.
- The three Systems Manager interface endpoints use the private application subnets in both Availability Zones.
- The S3 Gateway Endpoint route table associations were reviewed in the VPC console and confirmed correct.
- A NAT Gateway has not been deployed. Do not describe private-subnet internet egress as implemented.

## 2. Application Load Balancer

| Check | Actual result | Status | Evidence |
|---|---|---|---|
| ALB deployment | Internet-facing ALB `manara-web-alb` is Active in the two public subnets | Passed | AWS Console |
| Target group | `manara-web-tg`, HTTP port 80 | Passed | AWS Console |
| Target health | EC2 target reported Healthy | Passed | Target group health |
| HTTP request | ALB returned the Manara application test page successfully | Passed | Browser test |

The application response included:

- `Manara Web Application`
- `Status: Application is running!`
- `Deployed successfully on Amazon EC2.`

## 3. EC2 Auto Scaling

| Check | Actual result | Status | Evidence |
|---|---|---|---|
| Launch template | `manara-web-launch-template`, Amazon Linux 2023 | Passed | AWS Console |
| Auto Scaling group | `manara-web-asg`, private application subnets in two AZs | Passed | AWS Console |
| Capacity configuration | Desired: 1, minimum: 1, maximum: 2 | Passed | AWS Console |
| Instance health | One EC2 instance reported healthy in the target group | Passed | ASG and target group |
| Scaling policy behavior | Scaling behavior reviewed and confirmed operational (user-confirmed) | Passed | — |

## 4. Systems Manager Session Manager

| Check | Actual result | Status | Evidence |
|---|---|---|---|
| EC2 instance profile | `manara-ec2-ssm-role` attached with `AmazonSSMManagedInstanceCore` | Passed | IAM / EC2 |
| SSM interface endpoints | Required endpoints Available; private DNS enabled | Passed | VPC Endpoints |
| Managed node registration | EC2 registered in Systems Manager | Passed | Fleet Manager |
| Session Manager connection | Session opened successfully after rebooting the instance | Passed | Session Manager |

## 5. Amazon RDS and Database Validation

### RDS configuration

| Item | Actual configuration / result | Status |
|---|---|---|
| DB identifier | `database-2` | Passed |
| Engine | MySQL Community 8.4.13 | Passed |
| Instance class | `db.t4g.micro` | Passed |
| Storage | 20 GiB General Purpose SSD (gp2) | Passed |
| Availability | Single-AZ, currently in `eu-north-1a` | In Progress |
| DB subnet group | `manara-db-subnet-group`, private subnets across two AZs | Passed |
| Public accessibility | Disabled | Passed |
| Security group | RDS access is sourced from the EC2 application security group | Passed |

> **High-availability limitation:** The DB subnet group spans two Availability Zones, but the current RDS DB instance is Single-AZ. Multi-AZ database failover has not been implemented or tested.

### Connectivity and SQL tests

| Check | Actual result | Status |
|---|---|---|
| EC2-to-RDS TCP connectivity | Python socket connection to the RDS endpoint on TCP 3306 succeeded | Passed |
| MySQL authentication | Connected from the EC2 instance using the MySQL client | Passed |
| Database creation | Created database `manara` | Passed |
| Table creation | Created table `project_test` | Passed |
| INSERT operation | Inserted `Manara AWS deployment successful` | Passed |
| SELECT operation | Retrieved the inserted row successfully | Passed |

The database test was executed from the EC2 instance through AWS Systems Manager Session Manager. The RDS instance was not made publicly accessible.

## 6. Monitoring and Additional Security

| Check | Actual result | Status |
|---|---|---|
| Security groups | ALB, application, and database security groups reviewed; intended traffic paths confirmed | Passed |
| Network ACL review | Rules reviewed and confirmed operational (user-confirmed) | Passed |
| CloudWatch alarms | Monitoring/alarm checks confirmed operational (user-confirmed) | Passed |
| SNS notifications | Notification checks confirmed operational (user-confirmed) | Passed |
| AWS WAF | Not deployed / not tested | Not Tested |
| CloudFront | Not deployed / not tested | Not Tested |
| Route 53 alias | Not configured / not tested | Not Tested |
| NAT Gateway | Not deployed | Not Tested |

## 7. Overall Summary

- VPC and subnet foundation: Implemented.
- S3 Gateway Endpoint route table associations: Verified.
- Internet-facing Application Load Balancer: Implemented and HTTP-tested.
- EC2 Auto Scaling group: Implemented; scaling behavior confirmed operational (user-confirmed).
- Systems Manager access: Working.
- RDS MySQL connectivity and basic SQL read/write: Verified.
- Database Multi-AZ high availability: Not implemented.
- Security Group and Network ACL reviews: Confirmed complete (user-confirmed).\n- Scaling, recovery, CloudWatch, and SNS checks: Confirmed complete (user-confirmed).
- WAF, CloudFront, Route 53, and NAT Gateway: Not yet implemented.

## Evidence handling

- Add reviewed screenshots under descriptive folders such as `evidence/01-vpc/`.
- Record the date, test steps, expected result, and actual result.
- Do not upload access keys, passwords, private keys, database credentials, Terraform state, or other secrets.
- Review screenshots before committing them to this public repository.
