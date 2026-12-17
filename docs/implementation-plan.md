# Implementation Plan and Evidence Checklist

> Check an item only after completing it. Add screenshots, CLI output, configuration snippets, or test results as evidence.

## Phase 1 — Planning
- [ ] Select AWS Region and record why.
- [ ] Define VPC CIDR and subnet CIDRs without overlap.
- [ ] Select application port, runtime, and database engine.
- [ ] Estimate monthly cost in AWS Pricing Calculator.
- [ ] Configure AWS Budget and billing alerts.
- [ ] Review architecture diagram.

## Phase 2 — Networking
- [ ] Create VPC.
- [ ] Create public subnets in two AZs.
- [ ] Create private application subnets in two AZs.
- [ ] Create private database subnets in two AZs.
- [ ] Attach Internet Gateway.
- [ ] Configure public route tables.
- [ ] Create NAT Gateway(s) and private route tables.
- [ ] Configure Security Groups and NACLs.
- [ ] Verify route tables and subnet associations.

## Phase 3 — Compute and Load Balancing
- [ ] Create EC2 IAM instance role.
- [ ] Create Launch Template (no public IP).
- [ ] Configure application bootstrap / user data.
- [ ] Create target group and health check.
- [ ] Create internet-facing ALB in public subnets.
- [ ] Create Auto Scaling Group across private subnets.
- [ ] Configure target tracking policy.
- [ ] Verify healthy targets and application response.

## Phase 4 — Database
- [ ] Create DB subnet group.
- [ ] Create RDS Multi-AZ deployment.
- [ ] Disable public accessibility.
- [ ] Store credentials in Secrets Manager / Parameter Store.
- [ ] Permit DB traffic only from application Security Group.
- [ ] Verify application database connectivity.

## Phase 5 — Edge, DNS, and Protection
- [ ] Configure CloudFront origin to ALB.
- [ ] Define cache behaviors; avoid caching authenticated/dynamic responses unintentionally.
- [ ] Configure Route 53 alias record.
- [ ] Configure WAF with the correct scope and association.
- [ ] Validate HTTPS and origin behavior.

## Phase 6 — Operations
- [ ] Verify Systems Manager Session Manager access.
- [ ] Confirm no public SSH ingress.
- [ ] Configure CloudWatch dashboard and alarms.
- [ ] Configure SNS notification delivery.
- [ ] Confirm CloudTrail logging.

## Phase 7 — Tests and Evidence
- [ ] ALB health-check test.
- [ ] Instance replacement test.
- [ ] Auto Scaling scale-out test.
- [ ] Auto Scaling scale-in test.
- [ ] AZ/application-capacity resilience test.
- [ ] RDS failover test (if safe and permitted).
- [ ] WAF rule test.
- [ ] SNS alarm notification test.
- [ ] Capture evidence and update README deployment status.

## Phase 8 — Cost Cleanup
- [ ] Capture final evidence.
- [ ] Delete lab resources in dependency-aware order.
- [ ] Verify no billable resources remain.
- [ ] Record final cost observations.
