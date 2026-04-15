# SST v3

## What it is

SST (Serverless Stack) v3 is an infrastructure-as-code framework that wraps AWS CDK (Cloud Development Kit) with a developer experience layer. You write your infrastructure in TypeScript — SST constructs generate the underlying CloudFormation/CDK — and SST adds features that raw CDK lacks.

**Core additions over raw CDK**:

- **`sst dev` — live local development**: SST proxies AWS resources (Lambda functions, SQS consumers, etc.) to your local machine during development. Your local code handles requests from real AWS infrastructure in real time. No mocking, no local emulation, no slow redeploy cycles.
- **Type-safe resource bindings**: when you link an SST resource to a function or container (e.g. `link: [table, queue]`), SST generates a TypeScript module that exposes the resource's ARNs, URLs, and names as typed constants. No hardcoded ARN strings anywhere in application code.
- **Simpler construct API**: `sst.aws.Function`, `sst.aws.Queue`, `sst.aws.DynamodbTable`, `sst.aws.StaticSite` are thin wrappers with sensible defaults — the underlying CDK is still there if you need to escape the abstraction.
- **Stage isolation**: deploy separate environments (`dev`, `staging`, `prod`) with the same configuration, each getting its own isolated resource set.
- **Console**: a hosted dashboard at console.sst.dev showing logs, function invocations, and resource state across stages.

SST v3 differs from v2 in that it is build-tool-agnostic (not tied to Serverless Framework), and the `sst dev` tunnel is more stable and production-accurate.

## Useful links

- [SST v3 documentation](https://sst.dev/docs/)
- [SST getting started](https://sst.dev/docs/start/aws/simple)
- [SST `sst dev` explained](https://sst.dev/docs/live-lambda-development)
- [SST resource linking](https://sst.dev/docs/linking)
- [SST on GitHub](https://github.com/sst/sst)
- [AWS CDK documentation](https://docs.aws.amazon.com/cdk/v2/guide/home.html)
- [SST v3 vs v2 migration guide](https://sst.dev/docs/migrate.html)

## How it applies to PushBackLog

SST v3 is the IaC framework for all AWS infrastructure in PushBackLog. Infrastructure is defined in `infra/` (TypeScript), deployed with `sst deploy --stage prod`, and developed locally with `sst dev`.

**CDK experience transfers directly**: SST constructs use the same CDK concepts (stacks, constructs, outputs). When the SST abstraction is insufficient, you can use raw CDK constructs inside an SST stack. Nothing learned in CDK is wasted.

**Resource linking example**:

```typescript
// infra/main.ts
const table = new sst.aws.DynamodbTable("AppTable", {
  fields: { PK: "string", SK: "string" },
  primaryIndex: { hashKey: "PK", rangeKey: "SK" },
});

const queue = new sst.aws.Queue("RunDispatchQueue", {
  fifo: true,
  dlq: true,
});

const api = new sst.aws.Service("API", {
  image: { context: "./backend" },
  link: [table, queue, secret],   // <-- generates typed bindings
  environment: { NODE_ENV: "production" },
});
```

```typescript
// backend/src/db/client.ts  (generated bindings)
import { Resource } from "sst";
// Resource.AppTable.name — the DynamoDB table name, typed string
// Resource.RunDispatchQueue.url — the SQS queue URL, typed string
```

No ARN strings in application code. Refactoring a resource name in `infra/main.ts` causes a TypeScript error in every consumer — changes are tracked by the compiler.

**Stage isolation**: each developer runs `sst dev` against their own `dev-<username>` stage. Staging and production are separate stacks. A bug in dev never affects staging/prod.

**VPC integration**: SST's `Service` construct (for Fargate) accepts VPC and subnet configuration as CDK constructs, making VPC wiring part of the same TypeScript file as the application definition.
