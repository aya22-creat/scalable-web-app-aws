# Architecture Notes

## Design boundary

This document describes the target architecture for the Manara Project 1 brief. It is not a claim that AWS resources have already been provisioned.

The visual solution diagram is maintained in [architecture-diagram.md](architecture-diagram.md).

## Subnet layout

| AZ | Public subnet | Private application subnet | Private database subnet |
|---|---|---|---|
| AZ-A | ALB node / NAT Gateway A | EC2 Auto Scaling targets | RDS DB subnet group |
| AZ-B | ALB node / NAT Gateway B | EC2 Auto Scaling targets | RDS DB subnet group |

The internet-facing ALB spans public subnets in both AZs. EC2 instances are registered in its target group while remaining in private application subnets. RDS uses a DB subnet group covering private database subnets in both AZs and is not publicly accessible.

## DNS and content delivery

- The Route 53 application record is an Alias record pointing to the ALB, matching the Manara project brief.
- A separate static-assets hostname can be an Alias record pointing to CloudFront.
- CloudFront caches the `/static/*` path behavior. On a cache miss, it forwards the request to the ALB origin.
- Dynamic application requests use the Route 53 application record and go directly to the ALB.

The application must serve static assets under the configured path, and the CloudFront behavior, origin, cache policy, and invalidation approach must be configured during implementation.

## Security group intent

- `alb-sg`: inbound HTTPS from approved public sources; outbound to `app-sg` on the application port.
- `app-sg`: inbound application port from `alb-sg` only; outbound to `db-sg` on the database port and to required AWS/application dependencies.
- `db-sg`: inbound database port from `app-sg` only.

The exact ports depend on the selected application and database engine and must be finalized before deployment. Do not expose RDS publicly.

## Network ACL intent

Network ACLs provide stateless subnet-level filtering. Rules must account for both request and return traffic, including required ephemeral ports. Security Groups remain the primary stateful resource-level control.

## NAT design choice

For production-like AZ independence, use one NAT Gateway per AZ and route each private application subnet to the NAT Gateway in its own AZ. This improves resilience but increases cost. A lower-cost lab topology may use one NAT Gateway, with the availability and cross-AZ data-transfer trade-offs explicitly documented.

## WAF association

The baseline diagram associates a Regional WAF web ACL with the ALB and includes AWS managed protections aligned with the OWASP Top 10 objective in the project brief.

If CloudFront is also protected directly, configure a separate CloudFront-scope web ACL. CloudFront-scope and Regional web ACLs are distinct scopes and are not interchangeable. Final managed rule groups, exclusions, and logging settings must be reviewed to avoid disrupting legitimate application traffic.

## Auto Scaling

Use an EC2 Launch Template and an Auto Scaling Group spanning the two private application subnets. A target-tracking policy is part of the target design. The metric, target value, minimum/maximum capacity, cooldown behavior, and health-check grace period must be chosen and validated during implementation.

## Systems Manager access

Use Systems Manager Session Manager for administrative access rather than exposing SSH to the internet. Instances must have an appropriate IAM instance profile and network connectivity to Systems Manager endpoints, through NAT egress or suitable VPC endpoints.

## Database availability

Use an RDS DB subnet group covering private subnets in at least two AZs and enable Multi-AZ. The standby is for failover, not general read scaling. Keep database inbound access limited to the application security group.

## Items to decide before deployment

- Application runtime, AMI, and bootstrap/user data.
- Application listener/target port and health-check path.
- Database engine, version, instance class, and storage.
- Domain names and TLS certificate placement.
- CloudFront static asset path, origin, and cache policy.
- Auto Scaling metric and capacity bounds.
- WAF managed rule groups and test plan.
- NAT Gateway versus VPC endpoint cost/resilience trade-off.
