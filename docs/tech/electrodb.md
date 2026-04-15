# ElectroDB

## What it is

ElectroDB is a TypeScript-first DynamoDB client library that makes single-table design practical to implement and maintain. It sits between the raw DynamoDB Document Client (too verbose, no type safety) and a full ORM (too much abstraction, loses DynamoDB's query semantics).

You define typed **Entities** — each Entity is an object type with attributes, a primary key schema, and named indexes. ElectroDB generates all PK/SK composite logic, validates attribute types, and enforces that queries always include the required key attributes. The result is DynamoDB access code that is type-safe, readable, and testable, without hiding what's actually happening at the database layer.

**Key features**:

- **Entity definition**: declare attributes, key schemas, and indexes in one TypeScript object. No separate schema files.
- **Type inference**: TypeScript infers argument and return types from the entity definition. Passing the wrong attribute type is a compile error.
- **Query builder**: chainable, type-safe query API. Attempting to query a GSI without its partition key is a type error.
- **Collections**: group related Entities together to query across entity types in a single DynamoDB request (the single-table design "polymorphic query" pattern).
- **Transactions**: type-safe wrapper around DynamoDB transactions.
- **Condition expressions**: fluent API for conditional writes (optimistic locking, uniqueness checks).

## Useful links

- [ElectroDB documentation](https://electrodb.dev)
- [ElectroDB entity definition guide](https://electrodb.dev/en/modeling/entities/)
- [ElectroDB collections guide](https://electrodb.dev/en/modeling/collections/)
- [ElectroDB GitHub](https://github.com/tywalch/electrodb)
- [ElectroDB vs OneTable comparison](https://electrodb.dev/en/reference/other-libraries/)

## How it applies to PushBackLog

ElectroDB is the DynamoDB access library used throughout the PushBackLog backend.

**Entity + index definition example** (AutopilotRun):

```typescript
import { Entity } from 'electrodb';
import { client } from '../db/client';

export const RunEntity = new Entity({
  model: {
    entity: 'run',
    service: 'pushbacklog',
    version: '1',
  },
  attributes: {
    tenantId:   { type: 'string', required: true },
    projectId:  { type: 'string', required: true },
    runId:      { type: 'string', required: true },
    status:     { type: 'string', enum: ['queued', 'running', 'complete', 'failed', 'dlq'] },
    personaId:  { type: 'string', required: true },
    branchName: { type: 'string' },
    prUrl:      { type: 'string' },
    retryCount: { type: 'number', default: 0 },
    lastError:  { type: 'string' },
    queuedAt:   { type: 'string' },  // ISO timestamp
    startedAt:  { type: 'string' },
    completedAt:{ type: 'string' },
  },
  indexes: {
    // Primary: query all runs for a project
    primary: {
      pk: { field: 'PK', composite: ['tenantId', 'projectId'] },
      sk: { field: 'SK', composite: ['runId'] },
    },
    // GSI1: query runs by status (for queue health dashboard)
    byStatus: {
      index: 'GSI1',
      pk: { field: 'GSI1PK', composite: ['status'] },
      sk: { field: 'GSI1SK', composite: ['tenantId', 'runId'] },
    },
  },
}, client);

// Usage
const run = await RunEntity.get({ tenantId, projectId, runId }).go();
const failedRuns = await RunEntity.query.byStatus({ status: 'failed' }).go();
const tenantRuns = await RunEntity.query.primary({ tenantId, projectId }).go();
```

**Why not OneTable**: ElectroDB has stronger TypeScript inference (generics throughout the API), is more actively maintained, and doesn't require a separate schema file — the entity definition is the schema. It is more explicit about what queries produce, which is important when tuning GSI usage.

**Why not raw Document Client**: verbose, no type safety on attribute names or return shapes, composite key construction is manual and error-prone at scale.
