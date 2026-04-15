# AWS ECS Fargate + ECR

## What they are

### AWS ECS Fargate

ECS (Elastic Container Service) is AWS's container orchestration service. In **Fargate** launch mode, you run Docker containers without managing any servers or clusters. You provide a container image and resource requirements (CPU, memory); AWS provisions the underlying compute, runs the container, and tears it down when it finishes. You pay only for the duration the container runs, billed per-second.

This is often described as "serverless Docker". The mental model: define what to run and what resources it needs, and AWS handles everything else.

Key characteristics:
- **Ephemeral by default**: a Fargate task starts fresh every time with no persistent state on disk.
- **Task definition**: the blueprint for a task — which container image to use, how much CPU/memory, environment variables, IAM role, network config.
- **Task IAM role**: each task can be assigned an IAM role that grants it specific AWS permissions (e.g. read a specific Secrets Manager secret). The task cannot do anything beyond what its role permits.
- **VPC integration**: tasks run inside your VPC, with security groups controlling what network traffic is allowed.
- **Scaling**: ECS can run multiple concurrent tasks; there is no cluster capacity to pre-provision.

### AWS ECR (Elastic Container Registry)

ECR is AWS's managed Docker image registry. It stores versioned container images that Fargate tasks pull from. ECR is private by default (images require IAM authentication to pull), integrates natively with ECS/Fargate, and supports image vulnerability scanning.

## Useful links

- [AWS Fargate documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html)
- [ECS task definitions](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_definitions.html)
- [ECS task IAM roles](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html)
- [ECR documentation](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html)
- [AWS Fargate pricing](https://aws.amazon.com/fargate/pricing/)
- [Fargate task networking](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-networking.html)

## How it applies to PushBackLog

Fargate is used for two purposes in PushBackLog: running the **API server** as a long-running service, and running **persona execution sandboxes** as ephemeral one-off tasks.

### API server (long-running Fargate service)

The Fastify API runs as a Fargate **service** — ECS keeps the desired number of tasks running and replaces them if they crash. Behind an Application Load Balancer for HTTP traffic and a Network Load Balancer for WebSocket (Socket.io) connections.

### Persona execution sandbox (ephemeral Fargate tasks)

When an autopilot run is dispatched, the run consumer starts a new Fargate **task** from the agent container image. This task:

1. Reads its assigned run context from the API (tenantId, projectId, runId, backlog item, persona config).
2. Fetches the GitHub installation token from AWS Secrets Manager via its task IAM role.
3. Clones the repository, creates a branch, and begins work.
4. Streams log lines back to the API (which broadcasts them via Socket.io to connected clients).
5. Opens a PR and reports completion.
6. Stops. The container and its file system are destroyed.

**Isolation guarantees**:
- Each task has its own IAM role scoped to its specific run's secrets — it cannot read another tenant's tokens.
- The task runs in a private VPC subnet with egress restricted to GitHub, npm registry, PyPI, and the PushBackLog API. All other outbound traffic is blocked at the security group level.
- Ephemeral file system — no data persists between runs.

### Container image strategy

One general-purpose polyglot image for MVP, stored in ECR:
- Git, curl, common shell tools
- Node.js LTS
- Python 3.x
- The PushBackLog agent CLI

The image is built in CI, tagged with a git SHA, pushed to ECR, and the ECS task definition is updated to reference the new tag. Fargate pulls from ECR when launching a new task.

### VPC primer for this context

Private subnets host the Fargate tasks (no direct inbound from the internet). A NAT Gateway allows controlled outbound traffic. VPC Endpoints route traffic to DynamoDB, SQS, Secrets Manager, and ECR over AWS's private network (no public internet crossing). See [VPC + IAM](vpc-iam.md) for the full network architecture.
