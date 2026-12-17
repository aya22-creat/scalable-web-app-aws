# Implementation Results & Test Evidence

This document records the actual implementation and verification results of the scalable AWS web application.

> **Accuracy rule:** A test is marked Passed only after it has been executed and its evidence has been reviewed. Planned or unexecuted checks remain Not Tested.

## Status legend

- **Not Started** — implementation has not begun.
- **In Progress** — implementation or verification is underway.
- **Passed** — the check was executed and the expected result was observed.
- **Failed** — the check was executed and did not meet the expected result.
- **Blocked** — progress depends on an unresolved prerequisite.

## 1. VPC and Networking

| Item | Planned configuration | Actual result | Status | Evidence |
|---|---|---|---|---|
| VPC | 10.0.0.0/16 | Pending | Not Started | Pending |
| Public subnet A | 10.0.1.0/24, AZ A | Pending | Not Started | Pending |
| Public subnet B | 10.0.2.0/24, AZ B | Pending | Not Started | Pending |
| Private subnet A | 10.0.11.0/24, AZ A | Pending | Not Started | Pending |
| Private subnet B | 10.0.12.0/24, AZ B | Pending | Not Started | Pending |
| Internet Gateway | Attached to the VPC | Pending | Not Started | Pending |
| Route tables | Public and private routing reviewed | Pending | Not Started | Pending |

### Verification checklist

- [ ] VPC exists with the intended CIDR.
- [ ] Four subnets exist across two Availability Zones.
- [ ] Public subnet route table has the intended Internet Gateway route.
- [ ] Private subnet route table does not expose private instances directly to the internet.
- [ ] Screenshots are reviewed to ensure no sensitive information is exposed.

### Evidence files

Add reviewed screenshots under `evidence/01-vpc/` and link them here.

## 2. Application Load Balancer

| Check | Expected result | Actual result | Status | Evidence |
|---|---|---|---|---|
| ALB deployment | ALB is active in both public subnets | Pending | Not Started | Pending |
| Target health | Registered application targets become healthy | Pending | Not Started | Pending |
| HTTP request | Request receives the expected application response | Pending | Not Started | Pending |

## 3. EC2 Auto Scaling

| Check | Expected result | Actual result | Status | Evidence |
|---|---|---|---|---|
| Launch configuration/template | Instances launch with intended settings | Pending | Not Started | Pending |
| Multi-AZ placement | Instances can run across both private subnets | Pending | Not Started | Pending |
| Scaling activity | Scaling policy changes desired capacity as configured | Pending | Not Started | Pending |

## 4. Amazon RDS

| Check | Expected result | Actual result | Status | Evidence |
|---|---|---|---|---|
| DB subnet group | Includes private subnets in two AZs | Pending | Not Started | Pending |
| Multi-AZ configuration | Deployment is configured for Multi-AZ | Pending | Not Started | Pending |
| Network access | Database is not publicly accessible; access is restricted to the application security group | Pending | Not Started | Pending |

## 5. Monitoring and Security

| Check | Expected result | Actual result | Status | Evidence |
|---|---|---|---|---|
| CloudWatch metrics | Relevant metrics are visible | Pending | Not Started | Pending |
| Alarm notification | Configured alarm enters its test state and notification path is verified | Pending | Not Started | Pending |
| Security groups | Only required traffic is allowed | Pending | Not Started | Pending |
| Administrative access | No SSH/RDP open to the world; use approved secure access method | Pending | Not Started | Pending |

## 6. Overall Summary

- Infrastructure deployment: Not Started
- Functional testing: Not Started
- High availability validation: Not Started
- Security validation: Not Started
- Evidence review: Not Started

## Evidence handling

- Use descriptive filenames, for example `vpc-subnets-two-az.png`.
- Record the date, test steps, expected result, and actual result.
- Do not upload access keys, passwords, private keys, database credentials, Terraform state, or other secrets.
- Review screenshots before committing them to this public repository.
