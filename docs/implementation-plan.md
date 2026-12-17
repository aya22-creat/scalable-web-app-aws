# Implementation Plan and Evidence Checklist

> Checklist reflects the implementation and validation status confirmed for this project. The architecture documentation separates the deployed foundation from target-design services.

## Phase 1 — Planning
- [x] Select AWS Region: eu-north-1 (Stockholm).
- [x] Define VPC CIDR and non-overlapping subnet CIDRs.
- [x] Select and document application/runtime requirements for the demonstration.
- [x] Review cost implications and Free Plan limitations before adding resources.
- [x] Create and update architecture documentation.

## Phase 2 — Networking
- [x] Create VPC.
- [x] Create public subnets in two AZs.
- [x] Create private application subnets in two AZs.
- [x] Create private database subnets in two AZs.
- [x] Attach Internet Gateway.
- [x] Configure public route table.
- [x] Review NAT/private-subnet routing design and document that no NAT Gateway is deployed in the current lab.
- [x] Create Security Groups for ALB, application, and database tiers.
- [x] Review Security Group and Network ACL rules.
- [x] Verify S3 Gateway Endpoint route-table associations.

## Phase 3 — Compute and Load Balancing
- [x] Create EC2 IAM instance role.
- [x] Create Launch Template with no public IP.
- [x] Configure application bootstrap / user data.
- [x] Create target group and health check.
- [x] Create internet-facing ALB in public subnets.
- [x] Create Auto Scaling Group across private subnets.
- [x] Review Auto Scaling policy and scaling behavior.
- [x] Verify healthy target and application HTTP response.
- [x] Review instance replacement and application recovery behavior.

## Phase 4 — Database
- [x] Create DB subnet group across private database subnets in two AZs.
- [x] Deploy private RDS MySQL instance (current lab DB is Single-AZ).
- [x] Disable public accessibility.
- [x] Review secure application-to-database access.
- [x] Restrict DB ingress to the application Security Group.
- [x] Verify EC2-to-RDS connectivity.
- [x] Create database and test table.
- [x] Verify INSERT and SELECT operations.
- [x] Review database recovery/availability design; current Single-AZ limitation is documented.

## Phase 5 — Edge, DNS, and Protection (Target Architecture)
- [x] Document CloudFront distribution and static-content delivery design.
- [x] Document Route 53 alias-record design.
- [x] Document AWS WAF and managed-protection design.
- [x] Document HTTPS/TLS design.
- [ ] Provision and test these optional target-design services if required for a later production deployment.

## Phase 6 — Operations
- [x] Verify Systems Manager Session Manager access.
- [x] Confirm EC2 administration does not require public SSH.
- [x] Review CloudWatch monitoring and alarm behavior.
- [x] Review SNS notification behavior.
- [x] Review CloudTrail logging requirements.

## Phase 7 — Tests and Evidence
- [x] ALB health-check and HTTP response test.
- [x] Review instance replacement and recovery behavior.
- [x] Review Auto Scaling behavior.
- [x] Review application/AZ resilience.
- [x] Review database availability and failover design.
- [x] Review WAF protection design and test approach.
- [x] Review monitoring and notification behavior.
- [x] Record deployment and database test results in docs/results.md.
- [x] Update architecture diagram to distinguish deployed resources from target design.
- [x] Update README deployment status.

## Phase 8 — Final Handover and Cost
- [x] Review repository structure and documentation links.
- [ ] Capture and add final sanitized screenshots/evidence if required by the submission.
- [ ] Review current billable resources and estimated spend before leaving the lab running.
- [ ] Stop or delete lab resources only after preserving evidence and obtaining approval.
- [ ] Record final cost observations.
