# Architecture Notes

## Design boundary

This document describes the target architecture for the Manara Project 1 brief. It is not a claim that AWS resources have already been provisioned.

## Subnet layout

| AZ | Public subnet | Private application subnet | Private database subnet |
|---|---|---|---|
| AZ-A | ALB node / NAT Gateway A | EC2 Auto Scaling targets | RDS subnet group |
| AZ-B | ALB node / NAT Gateway B | EC2 Auto Scaling targets | RDS subnet group |

The internet-facing ALB spans public subnets in both AZs. EC2 instances are registered in its target group while remaining in private subnets. RDS is not assigned a public endpoint.

## Security group intent

- `alb-sg`: inbound HTTPS from approved public sources; outbound to `app-sg` on the application port.
- `app-sg`: inbound application port from `alb-sg` only; outbound to `db-sg` on the database port and to required AWS/application dependencies.
- `db-sg`: inbound database port from `app-sg` only.

The exact ports depend on the selected application and database engine and must be finalized before deployment.

## NAT design choice

For production-like AZ independence, use one NAT Gateway per AZ and route each private application subnet to the NAT Gateway in its own AZ. This improves resilience but increases cost. A lower-cost lab topology may use one NAT Gateway, with the availability and cross-AZ data-transfer trade-offs explicitly documented.

## WAF association

Choose the WAF attachment based on the protected entry point:
- CloudFront distribution: CloudFront-scope web ACL.
- Application Load Balancer: Regional web ACL.

If both layers are protected, configure the appropriate web ACL associations and explain the separate scopes.

## Database availability

Use an RDS DB subnet group covering private subnets in at least two AZs and enable Multi-AZ. The standby is for failover, not general read scaling. Keep database inbound access limited to the application security group.
