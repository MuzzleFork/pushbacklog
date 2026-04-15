# PushBackLog — Architecture Notes

> **Status**: Exploratory — core stack and infrastructure decisions confirmed; data model to be finalised  
> **Last updated**: 2026-04-15

---

## Overview

This document captures early architectural thinking. Nothing here is locked in — it exists to give structure to conversations about the system design as we refine requirements.

---

## High-Level Components

```
┌─────────────────────────────────────────────────┐
│                  Web App / API                   │
│   (tenant dashboard, refinement UI, run viewer) │
└────────────────────┬────────────────────────────┘
                     │
     ┌───────────────┼───────────────┐
     │               │               │
┌────▼────┐   ┌──────▼──────┐  ┌────▼─────┐
│ Tenancy │   │   Backlog   │  │ Persona  │
│ Service │   │   Service   │  │ Service  │
└─────────┘   └──────┬──────┘  └────┬─────┘
                     │              │
              ┌──────▼──────┐  ┌────▼──────────┐
              │  Backlog    │  │  Autopilot    │
              │ Integrations│  │  Execution    │
              │ (Jira,Mon.) │  │  Engine       │
              └─────────────┘  └───────┬───────┘
                                       │
                                ┌──────▼───────┐
                                │  Git Provider│
                                │  (GH, GL...) │
                                └──────────────┘
```

---

## Key Architectural Decisions

| # | Decision | Choice | Status |
|---|----------|--------|--------|
| 1 | Web frontend framework | [React + Vite](tech/react-vite.md) | **Confirmed** |
| 2 | Mobile framework | [React Native + Expo](tech/react-native-expo.md) | **Confirmed** |
| 3 | Backend language / runtime | [Node.js + TypeScript](tech/nodejs-typescript.md) | **Confirmed** |
| 4 | Frontend routing | File-based (see §Technology Stack) | **Confirmed** |
| 5 | Backend routing | File-based (see §Technology Stack) | **Confirmed** |
| 6 | Realtime transport | Bidirectional ([Socket.io](tech/socket-io.md) or equivalent — see §Technology Stack) | **Confirmed direction** |
| 7 | Database | [AWS DynamoDB](tech/dynamodb.md) | **Confirmed** |
| 8 | Multi-tenancy isolation model | `tenantId` partition key prefix on all tables | **Confirmed** |
| 9 | Job queue / background execution | [AWS SQS](tech/sqs-eventbridge.md) + [EventBridge](tech/sqs-eventbridge.md) | **Confirmed** |
| 10 | Persona execution sandbox | [AWS ECS Fargate](tech/fargate-ecr.md) (ephemeral tasks per run) | **Confirmed** |
| 11 | Auth provider | [Clerk](tech/clerk.md) | **Confirmed** |
| 12 | Deployment target | Full-AWS | **Confirmed** |
| 13 | AI model provider | Platform-provided (paid tiers) + BYOK throughout | **Confirmed** |
| 14 | API style | REST + tRPC (type-safe internal); designed for future public openability | TBD |
| 15 | IaC tool | [SST v3](tech/sst.md) (wraps CDK; better DX for full-stack TS) | **Confirmed** |
| 16 | Multi-region strategy | Single region initially; tenant-level region selection as paid feature later | **Confirmed** |

---

## Technology Stack

### Web Frontend — React + Vite

- **React** is the UI framework.
- **Vite** is the build tool and dev server — fast HMR, minimal config overhead.
- **File-based routing**: Vite does not ship a router, so a file-based router is layered on top. Candidates:
  - **[TanStack Router](tech/tanstack-router.md)** (file-based mode) — fully type-safe routes, first-class search param handling, excellent TS DX.
  - **React Router v7** (framework/"Remix" mode) — file-based conventions, loader/action pattern.
  - **Generouted** — lightweight Vite plugin that generates routes from the file system.
- **Preferred**: [TanStack Router](tech/tanstack-router.md) — strongest TypeScript story and no server-rendering requirement since Vite handles the SPA build.

### Mobile — React Native + Expo

- **[React Native](tech/react-native-expo.md)** for cross-platform iOS/Android.
- **[Expo](tech/react-native-expo.md)** (managed workflow preferred) for OTA updates, EAS Build, and streamlined delivery.
- **[Expo Router](tech/react-native-expo.md)** for file-based navigation — consistent mental model with the web file-based routing choice.
- Mobile client consumes the same backend API + realtime transport as the web client.

### Backend — Node.js + TypeScript

- **Node.js** runtime with TypeScript throughout.
- **File-based routing**: manually crafted route definition files are avoided. Candidates:
  - **[Fastify](tech/fastify.md)** + `@fastify/autoload` — loads route files from a directory tree automatically; mature, high performance.
  - **Hono** — lightweight, edge-compatible, supports file-based conventions with minimal glue; excellent TS support.
  - **Nitro** — framework-agnostic server engine with built-in file-based routing; used by Nuxt but works standalone.
- **Preferred**: [Fastify](tech/fastify.md) + `@fastify/autoload` — production-proven at scale, rich plugin ecosystem, natural fit for a multi-service Node.js codebase.

### Realtime Transport

Client apps (web + mobile) display live status of async autopilot runs, refinement updates, and notifications. Polling is unacceptable — the transport layer must be bidirectional and push-capable.

| Option | Notes |
|--------|-------|
| **[Socket.io](tech/socket-io.md)** | Well-known; handles WebSocket with HTTP long-poll fallback; rooms/namespaces map well to tenants and runs. Works with React (web) and React Native (Expo). |
| **native WebSocket (ws)** | Lighter than Socket.io; no fallback; requires more manual reconnection/presence logic. |
| **PartyKit** | Managed WebSocket infrastructure; scales without self-managing a Socket.io cluster. Worth evaluating. |
| **TRPC subscriptions** | If tRPC is chosen for the API layer, subscriptions over WebSocket give type-safe push events — avoids a separate socket layer. |

**Preferred direction**: [Socket.io](tech/socket-io.md) for its fallback resilience and built-in room/namespace model (maps cleanly to tenant-scoped channels). If tRPC wins the API decision, tRPC subscriptions may replace or supplement [Socket.io](tech/socket-io.md) for typed events.

**Key realtime events to support** (initial list):
- Autopilot run status changes (queued → running → completed/failed)
- Refinement score updates on backlog items
- PR raised / PR merged notifications
- User presence in shared refinement sessions

---

## API Design Principles

### Dual transport: Socket.io + REST

All significant business operations are accessible via **both** [Socket.io](tech/socket-io.md) and REST. This allows:

- **Web/mobile clients** to use Socket.io as the primary transport — lower latency, bidirectional, no polling overhead.
- **External integrations, CLI tools, and third-party services** to use REST — the universal lingua franca for service-to-service communication, easy to curl, test, and document.

**Implementation rule**: neither the Socket.io handlers nor the REST route handlers contain business logic. They are thin transport shims that call into a shared, transport-agnostic **service layer**. The service layer is the only place where application logic lives.

```
┌───────────────────────────────────────────────────┐
│                   API Process                     │
│                                                   │
│  ┌──────────────┐      ┌────────────────────┐    │
│  │  REST routes  │      │  Socket handlers   │    │
│  │ (Fastify)    │      │ (Socket.io)        │    │
│  └──────┬───────┘      └─────────┬──────────┘    │
│         │                        │                │
│         └──────────┬─────────────┘                │
│                    ▼                              │
│         ┌──────────────────────┐                 │
│         │   Service layer      │  ← all logic    │
│         │  (runService,        │    lives here   │
│         │   backlogService,    │                 │
│         │   personaService...) │                 │
│         └──────────────────────┘                 │
│                    │                              │
│         ┌──────────┴──────────┐                  │
│         ▼                     ▼                  │
│   DynamoDB / SQS        EventBridge              │
└───────────────────────────────────────────────────┘
```

**Socket.io event emission after mutations**: when a service layer function mutates state (e.g. a run's status changes), it emits a Socket.io event as part of the same operation. REST clients that poll will see the updated state; Socket.io clients receive the push immediately. The emission is not a separate concern — it is part of the service function's contract.

**REST responses**: REST endpoints always return the current state of the mutated resource in the response body, so REST clients are never left with a stale view after a write. They do not need a separate GET to refresh.

**Parity goal**: every action that can be triggered via the web UI can also be triggered via REST. This is a prerequisite for the public API (post-MVP) and enables PushBackLog's own CLI and future automation tooling.

---

## Database

**Confirmed**: [AWS DynamoDB](tech/dynamodb.md) as the primary data store.

- Zero ops — no cluster to manage, patch, or scale. AWS handles everything.
- Pay-per-request pricing; scales to any throughput without pre-provisioning.
- Natively integrated with IAM, SQS, Lambda, EventBridge, and Secrets Manager.
- Single-digit millisecond reads at any scale.

### Key design constraints with DynamoDB

DynamoDB rewards upfront schema thinking — ad-hoc queries are not its strength. Access patterns must be defined before the data model is finalised.

- Every table uses a composite key: `PK` (partition key) + `SK` (sort key).
- `tenantId` is always embedded in `PK` (e.g. `TENANT#<id>`) to enforce tenant isolation at the storage layer.
- A single-table design is preferred for related entities to minimise RCU/WCU overhead and simplify transactions.
- Global Secondary Indexes (GSIs) are used to support secondary access patterns (e.g. query all runs for a project).

> Single-table design to be detailed once access patterns are mapped from the [product requirements spec](product-requirements-spec.md).

### DynamoDB access layer — ElectroDB

**Recommended**: [ElectroDB](tech/electrodb.md) — TypeScript-first, actively maintained, production-proven single-table library.

ElectroDB sits between raw DynamoDB SDK calls and a full ORM. You define typed **Entities** and it generates all PK/SK logic, GSI queries, and condition expressions — while staying close enough to DynamoDB that you always know what query is being run.

**How we'd use it:**

```typescript
// Define an entity
const RunEntity = new Entity({
  model: { entity: 'run', service: 'pushbacklog', version: '1' },
  attributes: {
    tenantId:  { type: 'string', required: true },
    projectId: { type: 'string', required: true },
    runId:     { type: 'string', required: true },
    status:    { type: 'string', enum: ['queued','running','complete','failed'] },
    // ...
  },
  indexes: {
    primary: {
      pk: { field: 'PK', composite: ['tenantId'] },
      sk: { field: 'SK', composite: ['projectId', 'runId'] },
    },
    byStatus: {
      index: 'GSI1',
      pk: { field: 'GSI1PK', composite: ['status'] },
      sk: { field: 'GSI1SK', composite: ['tenantId', 'runId'] },
    },
  },
}, client);

// Usage — fully type-safe
const run = await RunEntity.get({ tenantId, projectId, runId }).go();
const failed = await RunEntity.query.byStatus({ status: 'failed' }).go();
```

- `tenantId` is always part of the key — isolation enforced at the query level.
- All access patterns are declared as named indexes — no ad-hoc queries possible.
- ElectroDB throws at the type level if you try to query without required key attributes.

> **Compared to OneTable**: ElectroDB has stronger TypeScript inference, is more actively maintained, and doesn't require a schema file — entity definitions are the schema. It's less magical and more explicit, which suits this project.

### Queue / Pub-Sub

**Confirmed**: AWS SQS + EventBridge.

| Service | Role |
|---------|------|
| **[SQS FIFO](tech/sqs-eventbridge.md)** | Autopilot run dispatch queue. FIFO guarantees ordering and exactly-once processing per `MessageGroupId`. |
| **[SQS Standard + DLQ](tech/sqs-eventbridge.md)** | Non-ordered internal tasks (e.g. webhook delivery retries). |
| **[EventBridge](tech/sqs-eventbridge.md)** | Internal event bus — run status changed, PR raised, refinement score updated. Decouples producers from consumers. |
| **[SNS](tech/sqs-eventbridge.md)** | Fan-out to multiple SQS queues or external webhooks. |

### Queue observability and operational management

**FIFO queue behaviour to be aware of**: in a FIFO queue, if a message fails, all subsequent messages with the same `MessageGroupId` are blocked until the failed message is resolved or moved to the DLQ. Unmanaged, this causes permanently stuck queues.

**Pattern to avoid stuck queues**:
- Each autopilot run gets its **own `MessageGroupId`** (the `runId`). A stuck run only blocks itself, not every other run.
- `maxReceiveCount` set low (e.g. 3) so failed messages move to the DLQ quickly and don't block the group.

**Job lifecycle tracking** — every queued task record lives in DynamoDB on the `AutopilotRun` item:

```
queueMessageId, queuedAt, startedAt, completedAt, failedAt,
retryCount, lastError, dlqMessageId?, status
```

This means a run record is always queriable for diagnosis, replay triggering, or status reporting — no separate ops table needed.

**Operational Slack integration**: cancelled — queue management is a feature of the in-app admin UI, not an external Slack tool. All operational human involvement stays inside PushBackLog.

**In-app queue management (admin UI)**:
- A dedicated **Queue Health** section in the admin area surfaces all runs with status `failed`, `dlq`, or `stalled`.
- Per-run actions available directly in the UI: **Retry** (re-queues with incremented `retryCount`), **Abandon** (marks terminal, unblocks investigation), **View logs** (surfaced from the Fargate run output).
- Aggregate view: DLQ depth, active run count, stalled run count — per tenant for platform admins, scoped to own tenant for tenant admins.
- CloudWatch alarms on DLQ depth still fire internally (for platform observability), but no Slack webhook. The alarm state is surfaced as a banner/badge in the admin UI via the API, driven by a scheduled Lambda or EventBridge poll.
- Retry is idempotent: the Fargate task checks `retryCount` on startup and the run record's `runId` prevents duplicate completions being recorded.

---

## Multi-Tenancy Model

**Confirmed**: `tenantId` as partition key prefix on every DynamoDB table.

- All PKs are prefixed: `TENANT#<tenantId>#<entityType>#<id>`.
- No query is possible without a `tenantId` — enforced at the data access layer (repository pattern in the Node.js service layer) on every operation.
- A middleware layer on the API validates the authenticated user's `tenantId` against the requested resource before any DB call is made.
- Tenant data can be hard-deleted by deleting all items with a given `tenantId` prefix — satisfies GDPR right to erasure.

---

## Persona Execution Sandbox

**Confirmed**: [AWS ECS Fargate](tech/fargate-ecr.md) — ephemeral tasks spun up per autopilot run.

### What Fargate is (primer)

Fargate is serverless Docker. You provide a container image; AWS runs it and bills you per second of CPU/memory used. There are no servers, no clusters to patch, and no capacity to pre-provision. Each autopilot run gets a fresh container that is torn down when the run ends.

[ECR](tech/fargate-ecr.md) (Elastic Container Registry) is simply AWS's private Docker image registry — where the container images are stored and versioned before Fargate pulls and runs them.

### Container image strategy

**Recommendation: one general-purpose polyglot image for MVP.**

The AI model does all the reasoning — the container just needs to be able to clone a git repo and run common commands (Node, Python, shell scripts). A single well-maintained image is far simpler to build CI/CD around, version, and iterate on than a fleet of per-runtime images. Specialist images can be added post-MVP if a specific runtime demands it.

MVP image contents:
- Git, curl, common shell tools
- Node.js LTS
- Python 3.x
- The PushBackLog agent CLI (the code that receives task context, drives the AI, runs commands, and reports back)

### Isolation per run

- Each Fargate task gets a **task-level IAM role** scoped to exactly what it needs: read the run's git token from Secrets Manager, write status back to the API. It cannot access any other tenant's secrets.
- The task runs inside a **VPC** (see §VPC below). Outbound internet is allowed only to: GitHub, npm registry, PyPI, and the PushBackLog API.
- All other outbound traffic is blocked at the security group level.
- The task's ephemeral storage is wiped when the container stops — no cross-run data leakage.

### Container image versioning and tenant pinning

Container images are tagged by git SHA and pushed to ECR on every CI build. The ECS task definition references an explicit image tag — not `latest`.

**Why tenant pinning matters**: if a platform update ships a change to the agent CLI that is breaking or behaviorally different, tenants mid-run or dependent on prior behaviour should not be silently affected. Breaking changes to the runtime should follow a deprecation cycle.

**Versioning strategy**:
- Images are tagged with a semantic version (e.g. `agent-v1.3.2`) in addition to the git SHA. The task definition for production runs always references a semver tag, never a mutable ref.
- The `agent runtime version` in use for a project is stored on the `Project` DynamoDB record; it defaults to the current stable version but can be pinned to an older supported version.
- When a new major/breaking version is released, existing tenants remain on their pinned version. A migration notice is surfaced in the UI, giving tenants a defined window (e.g. 90 days) before the old version reaches end-of-life and is removed from ECR.
- Minor/patch versions within a major are always forward-only (auto-upgraded); only breaking changes across major versions require explicit pinning.
- At most two major versions are supported concurrently. Once a major version is EOL, tenants still pinned to it receive a grace-period banner and are auto-migrated at EOL date.

**Implementation note**: the version stored on the Project record controls which ECS task definition revision is used when the run consumer dispatches a Fargate task. The task definition for each supported version is registered separately in ECS. The run consumer resolves the task definition ARN at dispatch time based on the project's pinned version.

### Run limits

- Maximum run duration: configurable per subscription tier (e.g. 15 min on Starter, 60 min on Pro).
- CPU/memory: configurable per run type; start with Fargate's minimum (0.25 vCPU / 512 MB) and tune based on real workloads.
- Cost ceiling: enforced via task timeout; over-running tasks are killed and the run is marked failed.

---

## VPC (Network Isolation)

> **Note**: VPC design will be walked through step by step as we get to implementation. This section captures the intent; detail will be added incrementally.

**What a VPC is (primer)**: A VPC (Virtual Private Cloud) is a private network inside AWS that you control. Think of it as your own walled section of the internet inside AWS — you decide which resources can talk to each other, and what can reach the public internet.

**Why we need one**: Fargate sandbox containers must be allowed to reach GitHub and npm, but must be blocked from reaching anything else — especially other tenants' resources. The VPC and its security groups are the enforcement layer for that.

**Planned VPC structure (high level)**:
- **Private subnets** for Fargate tasks — no direct inbound from the internet.
- **NAT Gateway** to allow controlled outbound internet access (GitHub, npm, PyPI, PushBackLog API).
- **Security groups** as the per-container firewall — only specific outbound ports/destinations allowed.
- **VPC Endpoints** for AWS services ([DynamoDB](tech/dynamodb.md), [SQS](tech/sqs-eventbridge.md), [Secrets Manager](tech/secrets-manager.md)) so traffic to AWS stays on AWS's private network and never crosses the public internet.

SST v3 and CDK handle VPC resource creation as code — we will walk through each component when we get to the IaC implementation. Access patterns need to be fully mapped before this is finalised.

**Key conventions**:
- `PK` = partition key, `SK` = sort key.
- All PKs are prefixed with `TENANT#<tenantId>` to enforce isolation.
- GSI = Global Secondary Index for secondary access patterns.

```
Entity         PK                              SK
------         --                              --
Tenant         TENANT#<id>                     #METADATA
User           TENANT#<tid>                    USER#<id>
Project        TENANT#<tid>                    PROJECT#<id>
BacklogItem    TENANT#<tid>#PROJECT#<pid>       ITEM#<id>
Persona        TENANT#<tid>                    PERSONA#<id>
AutopilotRun   TENANT#<tid>#PROJECT#<pid>       RUN#<id>
Integration    TENANT#<tid>                    INTEGRATION#<type>#<id>
AuditLog       TENANT#<tid>                    LOG#<timestamp>#<id>

GSI examples:
  GSI1: by status   — PK: RUN_STATUS#<status>  SK: TENANT#<tid>#RUN#<id>
  GSI2: by persona  — PK: PERSONA#<id>         SK: RUN#<timestamp>
```

---

## Authentication — Clerk

**Confirmed**: [Clerk](tech/clerk.md) replaces Cognito.

**Why Clerk over Cognito**:
- Social logins (GitHub, Google, etc.) are first-class — no custom federation config, no hosted UI hacks.
- For a developer-focused product, **GitHub OAuth as the primary login** is a natural fit — users already have GitHub accounts for the git integration.
- Clerk **Organizations** map directly to tenants — multi-tenancy is a first-class concept, not bolted on via custom attributes.
- Pre-built React components for sign-in/sign-up/user management — zero auth UI to build.
- Webhooks sync user and org events into DynamoDB (e.g. user created → provision tenant record).
- Generous free tier; pricing is per-MAU which scales proportionally.
- No credential management on our side — Clerk handles password hashing, session tokens, MFA, and OAuth flows.

**Auth flow**:
1. User signs in via Clerk (GitHub OAuth or email magic link).
2. Clerk issues a short-lived JWT; the PushBackLog API verifies it on every request using Clerk's JWKS public key.
3. The JWT contains the user's `orgId` (= `tenantId`) and `role` — no database lookup required to authorise most requests.
4. Clerk webhook → Lambda → DynamoDB: syncs org and membership changes to the tenant data model.

### Socket session credential revocation

A Socket.io connection is long-lived — a user could hold a connection open for hours or days. Authorisation state at handshake time is not necessarily valid for the life of the session. Events that must immediately invalidate a connection:

- User is disabled by a tenant admin.
- User's org membership is revoked.
- Tenant's subscription expires or is suspended.
- User's Clerk session is explicitly revoked (e.g. security logout from another device).

**Revocation mechanism**:
- On Socket.io handshake, the JWT is verified and the `userId` and `tenantId` are stored on the socket.
- A **periodic re-validation tick** runs every 5 minutes per connected socket. It fetches the user's current status from DynamoDB (or a short-TTL cache) and the tenant's subscription status. If either is invalid (disabled, expired, revoked), the socket is immediately disconnected with a `auth:revoked` event so the client can redirect to an appropriate state.
- Clerk webhook events for user/org changes (membership revoked, org suspended) also trigger an immediate targeted disconnect — the webhook handler looks up connected sockets for the affected `userId` / `tenantId` and emits disconnect. This is the fast path; periodic re-validation is the safety net.
- Subscription expiry events (from billing) publish to EventBridge → Lambda → targeted disconnect for all sockets in the tenant's room.

**Client behaviour**: on receiving `auth:revoked`, the client clears local state and redirects to the sign-in page with an appropriate message ("Your session has ended — please sign in again" or "Your subscription has expired").

**Future Enterprise SSO**: Clerk supports SAML and OIDC per organisation on its Enterprise plan — available when that tier is needed without architectural change.

---

## Multi-Region Strategy

**Confirmed**: Single region initially; tenant-level region selection as a paid feature post-MVP.

**Does GDPR require EU hosting?** No — GDPR governs data protection practices, not where data physically sits. AWS's Data Processing Addendum (DPA) and Standard Contractual Clauses (SCCs) satisfy GDPR's cross-border transfer requirements even when data is in an AU region. You do not need an EU deployment to be GDPR-compliant.

**However** — enterprise EU customers will often *contractually* require data residency in the EU regardless of legal sufficiency. This is a commercial pressure, not a legal one.

**Strategy**:
- **MVP**: Single region (`ap-southeast-2`, Sydney). Early adopters will be local; latency and familiarity are both best served by starting in-region. Melbourne (`ap-southeast-4`) exists but has a reduced service catalogue — several services used in this stack (including full ECS Fargate feature parity and some EventBridge targets) are only available in Sydney.

  **Services in our stack not available in Melbourne (`ap-southeast-4`)**:

  | Service | Reason it matters |
  |---------|------------------|
  | **Amazon Bedrock** | AWS-native LLM inference. Not available in `ap-southeast-4`. If we ever route AI inference through Bedrock (e.g. for data-residency guarantees or pricing), we'd need Sydney or a cross-region call. |
  | **Amazon SES** | Transactional email (e.g. system notifications, billing alerts). Not available in `ap-southeast-4`. Would require either SES from a different region or a third-party email provider (e.g. Resend, Postmark). |
  | **AWS IAM Identity Center** | Enterprise SSO management. Not available in `ap-southeast-4`. Not needed for MVP (Clerk handles SSO), but relevant if we ever move auth back in-house. |

  All core services used in the MVP stack — ECS Fargate, DynamoDB, SQS, EventBridge, SNS, S3, ECR, Secrets Manager, Lambda, VPC, IAM, KMS, CloudWatch — are available in both Sydney and Melbourne. Sydney is the correct choice now and unlocks these additional services without any other trade-off.

  > **Note**: AWS service availability for newer regions evolves continuously. Always verify against the [AWS Services by Region table](https://aws.amazon.com/about-aws/global-infrastructure/regional-product-services/) before committing to a region-specific service.
- **Growth tier**: Offer US (`us-east-1`), EU (`eu-west-1`), and additional APAC regions as paid data-residency options. When a tenant selects a region, all their data — DynamoDB, Fargate runs, Secrets Manager entries — lives in that region.
- **Architecture requirement now**: the IaC (SST/CDK) must be parameterised by region from day one. No region should be hardcoded anywhere in the stack. This makes adding a region a deployment operation, not a code change.

---

## Deployment Target
|--------|------|
| **pushbacklog.com** | Marketing site and primary landing page. Separate frontend build. |
| **pushbacklog.app** | The product — authenticated tenant dashboard, refinement UI, run viewer. |
| pushbacklog.ai / .work / .tech / .io | Redirect to `.com` or `.app` as contextually appropriate. |

This means two distinct frontend applications:
1. **Marketing site** (`pushbacklog.com`) — public-facing, SEO-optimised, likely statically generated (Astro or Next.js are good candidates here even if the product app is Vite).
2. **Product app** (`pushbacklog.app`) — React + Vite SPA behind authentication.

---

## Deployment Target

**Confirmed**: Full-AWS.

| Service | Role |
|---------|------|
| **[ECS Fargate](tech/fargate-ecr.md)** | API server containers + persona execution sandbox tasks |
| **[DynamoDB](tech/dynamodb.md)** | Primary data store |
| **[SQS](tech/sqs-eventbridge.md)** | Autopilot run queues, dead-letter queues |
| **[EventBridge](tech/sqs-eventbridge.md)** | Internal event bus between services |
| **[SNS](tech/sqs-eventbridge.md)** | Fan-out / webhook delivery |
| **[Clerk](tech/clerk.md)** | Auth provider — social logins, Organizations (tenants), JWT issuance |
| **[Secrets Manager](tech/secrets-manager.md)** | GitHub App private key, integration API keys, per-tenant secrets |
| **[CloudFront](tech/cloudfront-s3.md)** | CDN for the React + Vite frontend (pushbacklog.app) and marketing site |
| **[S3](tech/cloudfront-s3.md)** | Static asset hosting, run log archival |
| **[ECR](tech/fargate-ecr.md)** | Container image registry for Fargate tasks |
| **[VPC](tech/vpc-iam.md)** | Network isolation for Fargate tasks; egress rules for sandbox security |
| **[IAM](tech/vpc-iam.md)** | Fine-grained per-task roles; no shared credentials |

**IaC**: **[SST v3](tech/sst.md)** — wraps AWS CDK (TypeScript), so existing CDK knowledge transfers directly. [SST v3](tech/sst.md) adds:
- `sst dev`: live local development against real AWS resources (no mocking needed)
- `Resource` bindings: type-safe references between resources (e.g. a Lambda automatically knows a Queue's URL without hardcoding ARNs)
- Simpler, higher-level constructs for Lambda, SQS, DynamoDB, Fargate, etc.
- Still outputs standard CloudFormation; you can drop to raw CDK constructs when needed

All infrastructure defined in TypeScript alongside the application code — same language, same repo, same CI pipeline.

---

## Security Considerations

### Compliance targets

**Confirmed**: GDPR and SOC 2 Type II are design inputs from day one.

- Data model must support hard deletion of all personal data linked to a user or tenant (right to erasure).
- Consent and data processing records required.
- Audit log is mandatory (all admin actions, all autopilot runs, all data access that touches PII).
- Data residency options must be available at the deployment/infrastructure level.
- SOC 2 controls (logical access, change management, availability, incident response) must be considered in every architectural decision, not added post-launch.

### General security

- All tenant data access enforced at the data layer (`tenantId` scoping on every query), not only the application layer.
- GitHub access via [GitHub App](tech/github-apps.md) installation tokens — short-lived (1h), auto-refreshed via the [GitHub App](tech/github-apps.md) private key stored in **[AWS Secrets Manager](tech/secrets-manager.md)**. No long-lived user tokens or SSH keys stored. All integration API keys stored in [Secrets Manager](tech/secrets-manager.md); injected into [Fargate](tech/fargate-ecr.md) tasks via task [IAM](tech/vpc-iam.md) role at runtime, never in environment variables or logs.
- Persona execution runs in isolated sandboxes with no access to other tenants' data.
- Audit log mandatory for all administrative actions and all autopilot runs (SOC 2 requirement).
- Rate limiting and abuse prevention required on all public endpoints.
- Secrets never logged or surfaced in run output.

---

## Cost-to-Serve Tracking

Several platform operations have a direct, attributable cost that varies with tenant usage. To ensure the platform is priced correctly and to identify unprofitable usage patterns early, cost-to-serve is tracked per tenant and per project.

### Cost drivers

| Driver | Service | Billing basis |
|--------|---------|--------------|
| AI model inference | OpenAI / Anthropic / etc. | Per token (input + output) |
| Fargate task execution | AWS ECS Fargate | Per vCPU-second + per GB-memory-second |
| SQS message operations | AWS SQS | Per API call (negligible individually, trackable in aggregate) |
| DynamoDB read/write | AWS DynamoDB | Per request unit (on-demand) |
| S3 storage + requests | AWS S3 | Per GB stored + per request |
| CloudFront data transfer | AWS CloudFront | Per GB transferred |
| Secrets Manager reads | AWS Secrets Manager | Per 10,000 API calls |

AI inference and Fargate compute are the dominant cost drivers and must be captured at the per-run level. The others are tracked in aggregate.

### Per-run cost recording

Every `AutopilotRun` DynamoDB record captures:

```
costUsd: {
  aiInputTokens:   number,   // tokens sent to the model
  aiOutputTokens:  number,   // tokens received from the model
  aiCostUsd:       number,   // calculated at model's $/1k token rate
  fargateVcpuSec:  number,   // measured task duration × vCPU allocation
  fargateMemGbSec: number,
  fargateCostUsd:  number,
  totalCostUsd:    number,
}
```

The Fargate agent CLI reports token counts at run completion. Task duration is measured from task start to stop timestamps. Unit costs are captured as platform configuration (updated when AWS/model pricing changes).

### Tenant-level cost aggregation

A DynamoDB GSI or periodic Lambda aggregation maintains a rolling cost summary per tenant per billing period:

```
Entity: TenantCostSummary
  tenantId, billingPeriod (YYYY-MM),
  totalRunCostUsd, totalAiCostUsd, totalInfraCostUsd, runCount
```

This feeds:
- **Internal platform analytics**: identify tenants whose usage cost exceeds their subscription revenue (loss-making accounts that need tier enforcement or pricing adjustment).
- **Tenant-facing usage dashboard** (post-MVP): tenants can see their AI/compute consumption, allowing them to understand costs and manage usage.
- **Quota enforcement**: per-tier run limits can be calibrated against real cost data rather than guesses.

### Pricing evolution

The cost-to-serve data is the foundation for evolving pricing. Initial tier limits will be conservative estimates; once real data exists, tier thresholds can be adjusted to ensure each tier is profitable at the expected usage level. AI cost in particular is volatile — pass-through pricing or a consumption add-on model may be introduced for high-volume tiers.

---

## AWS Account Setup

No AWS accounts have been provisioned yet. This section captures the recommended approach before any infrastructure is created.

### Account structure — AWS Organizations

The AWS best practice for any multi-environment production workload is to use **AWS Organizations**: a single management account (sometimes called the "root" or "payer" account) that parents several member accounts, each isolated from one another. Never run workloads directly in the management account.

**Recommended account layout for PushBackLog**:

| Account | Purpose |
|---------|---------|
| **Management** | Billing consolidation, AWS Organizations, IAM Identity Center (SSO). No workloads. |
| **Security / Audit** | CloudTrail log archive, AWS Config aggregator, GuardDuty aggregator. Read-only for most humans. |
| **Shared Services** | ECR (container image registry shared across environments), shared CI/CD tooling if needed. |
| **Dev** | Individual developer sandboxes; `sst dev` live development. Loose guardrails; easy to destroy and recreate. |
| **Staging** | Production-like environment for integration testing and pre-release validation. Mirrors production config. |
| **Production** | Live workloads, real tenant data. Tightest IAM, SCPs, and change controls. |

This layout provides hard blast-radius isolation — a misconfigured or accidently-expensive dev environment cannot affect the production account's resources, IAM roles, or billing controls.

For MVP, a simplified three-account structure (Management + Dev + Production) is acceptable, with Staging added before the first external users onboard.

### AWS Organizations Service Control Policies (SCPs)

SCPs are account-level guardrails set by the management account that no IAM role — including the account's own root user — can override. Key SCPs to apply from day one:

- **Restrict allowed regions**: deny all AWS API calls outside `ap-southeast-2` (and `us-east-1`/`eu-west-1` as they are added). Prevents accidental resource provisioning in unintended regions.
- **Require MFA on root**: deny all usage of account root credentials without MFA.
- **Deny disabling CloudTrail**: prevent audit log tampering — required for SOC 2.
- **Deny leaving the organisation**: member accounts cannot detach from the organisation unilaterally.

### IAM Identity Center (SSO)

Set up **AWS IAM Identity Center** in the management account as the single sign-on entry point for all human access to all accounts. Key points:

- All engineers access AWS via SSO, never via IAM user long-term credentials.
- No permanent IAM access keys are issued to humans; all console and CLI access uses short-lived SSO sessions (`aws sso login`).
- Permission sets (role collections) are defined once in IAM Identity Center and assigned per account — e.g. `Developer` permission set in Dev account, `ReadOnly` in Production.
- IAM Identity Center is **not available in `ap-southeast-4` (Melbourne)** — this is one of the reasons that Sydney is required for the management account. It is available in `ap-southeast-2` (Sydney).

### Budgets and billing alerts

Cost control must be in place before any workloads run. Services like Fargate, DynamoDB (on-demand), and Lambda auto-scale — an accidental infinite loop or runaway task can generate unexpected charges.

**Set up immediately after account creation**:

1. **AWS Budgets** on each account:
   - Monthly spend alert at a comfortable threshold (e.g. $50/month during development).
   - Forecasted spend alert at 80% and 100% of budget.
   - Email + SNS notification to the owner.
2. **Billing anomaly detection**: AWS Cost Anomaly Detection is a free service that uses ML to detect unusual spending patterns. Enable it on the management account immediately.
3. **Free Tier tracking**: the AWS Free Tier covers many services within limits. New accounts get 12 months of free tier for compute and storage. Monitor free tier usage in the billing console to avoid surprise charges when limits are crossed.

**Approximate monthly cost during active development on MVP** (illustrative, Sydney region):

| Service | Usage estimate | Approx. cost |
|---------|---------------|-------------|
| ECS Fargate | A few hours/day of dev API containers | ~$5–15 |
| DynamoDB | Low on-demand reads/writes | < $1 |
| SQS | Minimal message volume | < $1 |
| ECR | 1–2 images stored | < $1 |
| Lambda | Low invocation count | Free tier |
| CloudWatch Logs | Dev log volume | $1–5 |
| Secrets Manager | 5–10 secrets | ~$2 |
| NAT Gateway | Low data transfer | $5–10 |
| **Total dev environment** | | **~$15–35/month** |

Production costs scale with actual usage (primarily Fargate task-hours for autopilot runs and AI model tokens, which are billed separately to the AI provider). Start with budget alerts at $100/month in production and adjust upward as real usage is measured.

### Getting started — step-by-step

1. **Create a personal AWS account** (if not already — this becomes the management account temporarily or permanently).
2. **Enable MFA on the root user** of the management account immediately.
3. **Enable AWS Organizations** in the management account (free service).
4. **Create member accounts** for Dev and Production via Organizations (accounts created this way are pre-enrolled, no separate email confirmation dance).
5. **Enable IAM Identity Center** in the management account (`ap-southeast-2`). Connect to a personal email/identity or to Google Workspace if SSO is desired.
6. **Apply SCPs**: at minimum, restrict regions and deny CloudTrail disable.
7. **Enable AWS Budgets** and Cost Anomaly Detection on the management account.
8. **Bootstrap SST** in the Dev account: `sst bootstrap` (provisions an S3 bucket and ECR repo for CDK/SST assets). This is the only setup step required before `sst deploy` can run.
9. **Set up a shared ECR repository** in the Shared Services account (or Dev account for now) for the agent container image.
10. Deploy the first `sst dev` environment against the Dev account.

### Cost implications of the account structure itself

AWS Organizations, IAM Identity Center, SCPs, and AWS Budgets are all **free services**. The only cost overhead from the multi-account structure is the NAT Gateway in each account that needs outbound internet access (one per account, ~$5–10/month). For MVP, sharing a single Dev account and a single Production account keeps this overhead minimal.

---

## Open Architecture Questions

| # | Question | Notes |
|---|----------|-------|
| 1 | [DynamoDB](tech/dynamodb.md): single-table vs multi-table? | Single-table preferred; access patterns need to be mapped. [ElectroDB](tech/electrodb.md) confirmed as the access library. |
| 2 | Real-time collaboration on refinement? | Still open — affects whether API Gateway WebSocket or AppSync is needed. |
| 3 | API style: REST vs tRPC? | Still open — affects realtime subscriptions pattern. |
| 4 | Marketing site framework? | Astro or Next.js for pushbacklog.com (SEO-optimised, static). To decide. |
