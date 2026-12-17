# Implementation Plan and Evidence Checklist

> Mark an item complete only after implementation and verification. The current state is recorded below; planned components are not treated as deployed.

## Phase 1 — Planning
- [x] Select AWS Region: eu-north-1 (Stockholm).
- [x] Define VPC CIDR and non-overlapping subnet CIDRs.
- [ ] Select and document final application/runtime requirements.
- [ ] Estimate current and target monthly costs.
- [ ] Configure AWS Budget and billing alerts.
- [x] Create and update architecture documentation.

## Phase 2 — Networking
- [x] Create VPC.
- [x] Create public subnets in two AZs.
- [x] Create private application subnets in two AZs.
- [x] Create private database subnets in two AZs.
- [x] Attach Internet Gateway.
- [x] Configure public route table.
- [ ] Create NAT Gateway(s) and private route tables (not deployed; review cost and necessity first).
- [x] Create Security Groups for ALB, application, and database tiers.
- [ ] Complete and record Security Group and Network ACL rule review.
- [ ] Verify S3 Gateway Endpoint route-table associations.

## Phase 3 — Compute and Load Balancing
- [x] Create EC2 IAM instance role.
- [x] Create Launch Template with no public IP.
- [x] Configure application bootstrap / user data.
- [x] Create target group and health check.
- [x] Create internet-facing ALB in public subnets.
- [x] Create Auto Scaling Group across private subnets.
- [ ] Configure and validate target tracking scaling policy.
- [x] Verify healthy target and application HTTP response.
- [ ] Test instance replacement, scale-out, and scale-in.

## Phase 4 — Database
- [x] Create DB subnet group across private database subnets in two AZs.
- [ ] Deploy RDS Multi-AZ (current DB is Single-AZ; review cost before modification).
- [x] Disable public accessibility.
- [ ] Store application credentials in Secrets Manager / Parameter Store.
- [x] Restrict DB ingress to the application Security Group.
- [x] Verify EC2-to-RDS connectivity.
- [x] Create database and test table.
- [x] Verify INSERT and SELECT operations.
- [ ] Validate database failover.

## Phase 5 — Edge, DNS, and Protection
- [ ] Configure CloudFront origin to ALB.
- [ ] Define and test safe cache behaviors.
- [ ] Configure Route 53 alias records (requires a domain).
- [ ] Configure AWS WAF with correct scope and association.
- [ ] Configure HTTPS and validate TLS/origin behavior.

## Phase 6 — Operations
- [x] Verify Systems Manager Session Manager access.
- [x] Confirm EC2 administration does not require public SSH.
- [ ] Configure CloudWatch dashboard and alarms.
- [ ] Configure and test SNS notification delivery.
- [ ] Verify CloudTrail logging.

## Phase 7 — Tests and Evidence
- [x] ALB health-check test.
- [ ] Instance replacement test.
- [ ] Auto Scaling scale-out test.
- [ ] Auto Scaling scale-in test.
- [ ] Application/AZ capacity resilience test.
- [ ] RDS failover test (if safe and permitted).
- [ ] WAF rule test.
- [ ] SNS alarm notification test.
- [x] Record current deployment and database test results in docs/results.md.
- [x] Update architecture diagram to distinguish deployed resources from target design.
- [x] Update README deployment status.

## Phase 8 — Cost Cleanup
- [ ] Review all billable resources and current estimated spend.
- [ ] Capture final evidence before cleanup.
- [ ] Delete lab resources in dependency-aware order when approved.
- [ ] Verify no billable resources remain.
- [ ] Record final cost observations.
