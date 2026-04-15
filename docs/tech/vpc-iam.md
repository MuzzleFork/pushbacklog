# AWS VPC + IAM

## What they are

### AWS VPC (Virtual Private Cloud)

A VPC is a logically isolated network within AWS that you fully control. Every resource you deploy (Fargate tasks, Lambda functions, RDS, etc.) must be placed in a VPC or configured to connect to one. You define:

- **Subnets**: subdivisions of the VPC's IP range, placed in specific Availability Zones. Resources in a **public subnet** can have public IPs and a direct route to the internet. Resources in a **private subnet** can only be reached from within the VPC unless explicitly routed outward.
- **Internet Gateway (IGW)**: allows resources in public subnets to send and receive traffic from the internet.
- **NAT Gateway**: allows resources in private subnets to make outbound internet requests (e.g. reaching GitHub) without being reachable from the internet themselves.
- **Security Groups**: stateful firewalls attached to individual resources. You define which inbound ports and source IPs are allowed, and which outbound ports and destinations are allowed.
- **VPC Endpoints**: private connections between your VPC and AWS services (DynamoDB, SQS, Secrets Manager, S3, ECR) that bypass the public internet entirely.

### AWS IAM (Identity and Access Management)

IAM is the permission system for every AWS resource. Every API call to AWS is authorised by IAM. Key concepts:

- **Role**: a named set of permissions. Unlike a user, a role is assumed by an AWS service (Lambda, Fargate task, etc.) rather than a person. There are no long-term credentials — AWS issues short-lived tokens when a role is assumed.
- **Policy**: a JSON document (or managed rule) that lists what actions are allowed or denied on which resources.
- **Principle of least privilege**: every role should grant only the exact permissions it needs, nothing more.

## Useful links

- [VPC documentation](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [VPC subnets explained](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html)
- [Security groups](https://docs.aws.amazon.com/vpc/latest/userguide/security-groups.html)
- [NAT Gateway](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
- [VPC Endpoints](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-endpoints.html)
- [IAM documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
- [IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)

## How it applies to PushBackLog

### VPC design

The PushBackLog VPC will be walked through step by step during implementation. The high-level intent:

```
VPC: 10.0.0.0/16
  Public subnets (2 AZs)
    - Application Load Balancer (HTTP/HTTPS)
    - NAT Gateway (outbound internet for private subnet resources)
  Private subnets (2 AZs)
    - API Fargate service
    - Persona execution Fargate tasks
    - Lambda functions (SQS consumers, webhook handlers)

VPC Endpoints (private traffic to AWS services):
  - DynamoDB      → no public internet for DB reads/writes
  - SQS           → no public internet for queue operations
  - Secrets Manager → no public internet for secret retrieval
  - ECR           → no public internet for container image pulls
  - S3            → no public internet for log archival

Security Groups:
  - ALB inbound:  443 from 0.0.0.0/0 (public HTTPS)
  - API tasks:    inbound from ALB only; outbound to Secrets Manager, SQS, DynamoDB endpoints
  - Execution tasks: NO inbound; outbound to GitHub (443), npm (443), PyPI (443), API (443) only
```

**Key sandboxing requirement**: persona execution tasks are in the same VPC but their security group allows only the minimum necessary outbound destinations. They cannot reach the DynamoDB endpoint, cannot call the SQS queue directly, and cannot reach other tenants' resources. All reporting goes through the API.

### IAM role design

| Role | Permissions |
|------|-------------|
| API Fargate task | Read/write DynamoDB; SQS send/receive; read Secrets Manager (GitHub App private key); ECR pull |
| Execution Fargate task | Read Secrets Manager (specific run's git token only, by ARN); HTTP/S to API only |
| GitHub webhook Lambda | Read Secrets Manager (signing secret); pub to EventBridge |
| Clerk webhook Lambda | Write DynamoDB (tenant/user sync); pub to EventBridge |
| EventBridge → SQS | SQS send to run dispatch queue |

SST v3 and CDK generate the IAM role and policy definitions as code — each role is as narrow as possible, reviewed in code review, and auditable in CloudTrail.
