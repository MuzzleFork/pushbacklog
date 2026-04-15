# AWS Secrets Manager

## What it is

AWS Secrets Manager is a managed service for storing, retrieving, and rotating secrets — API keys, database credentials, private keys, tokens, and any other sensitive configuration that must not live in source code or environment variables.

Key features:
- **Encryption at rest**: all secrets are encrypted using AWS KMS (Key Management Service). You never handle encryption yourself.
- **IAM-controlled access**: access to each secret is governed by IAM policy. Only the specific IAM roles that need a secret can read it.
- **Automatic rotation**: Secrets Manager can automatically rotate secrets on a schedule (e.g. rotate the GitHub App private key every 90 days) by invoking a Lambda function.
- **Versioning**: multiple versions of a secret are retained, allowing rollback and zero-downtime rotation.
- **Audit trail**: every read and write to a secret is logged in AWS CloudTrail — critical for SOC 2 compliance.

**How secrets are accessed at runtime**: a Fargate task or Lambda function calls the Secrets Manager API using its IAM role credentials to retrieve a secret value. The secret is never passed as an environment variable — it is fetched from the API on startup or on demand. If the secret is rotated, the next task invocation retrieves the new value automatically.

## Useful links

- [Secrets Manager documentation](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)
- [Using Secrets Manager with IAM](https://docs.aws.amazon.com/secretsmanager/latest/userguide/auth-and-access.html)
- [Automatic secret rotation](https://docs.aws.amazon.com/secretsmanager/latest/userguide/rotating-secrets.html)
- [Secrets Manager pricing](https://aws.amazon.com/secrets-manager/pricing/)
- [AWS KMS documentation](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html)

## How it applies to PushBackLog

Secrets Manager stores every sensitive credential in the PushBackLog platform.

| Secret | Who accesses it | Notes |
|--------|----------------|-------|
| GitHub App private key | API server (Fargate) | Used to generate GitHub App installation access tokens on demand |
| Per-tenant GitHub installation ID | API server | Combined with the private key to generate scoped tokens |
| Clerk webhook signing secret | Lambda (Clerk webhook handler) | Verifies webhook payloads from Clerk |
| Integration API keys (Jira, Monday, etc.) | API server | Post-MVP; per-tenant, per-integration |

**Task IAM role scoping**: each Fargate persona execution task is granted an IAM role that permits reading only the specific secrets required for its run (the git token for its tenant). It cannot enumerate secrets or read secrets belonging to other tenants. This is enforced by the IAM policy attached to the task role — a resource-level permission using the secret's ARN.

**SOC 2 compliance**: CloudTrail logs every Secrets Manager API call, providing a complete audit trail of which role accessed which secret and when. This is a key SOC 2 control.

**No secrets in environment variables**: environment variables in container definitions and Lambda configs are visible in the AWS console, in logs, and potentially in crash dumps. All sensitive values are fetched from Secrets Manager at runtime, not injected as env vars at deploy time.
