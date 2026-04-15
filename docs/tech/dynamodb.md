# AWS DynamoDB

## What it is

Amazon DynamoDB is a fully managed, serverless NoSQL key-value and document database. AWS operates everything — hardware provisioning, replication, patching, scaling, and backups — with zero operational input required. It is designed to deliver single-digit millisecond performance at any scale, from a handful of requests per day to millions per second.

**Core concepts**:

- **Table**: the top-level container. DynamoDB has no schemas — items in the same table can have different attributes.
- **Primary key**: every item is identified by a **partition key** (PK) alone, or a composite of partition key + **sort key** (SK). The key design determines what queries are fast and what requires a scan (expensive).
- **Item**: a single record — a JSON-like document with typed attributes.
- **Global Secondary Index (GSI)**: a secondary index with a different PK/SK. Enables additional access patterns without duplicating tables.
- **On-demand pricing**: pay per read/write request unit. No minimum throughput to reserve; scales to zero cost when idle.
- **DynamoDB Streams**: a time-ordered changelog of all writes — useful for triggering downstream actions (e.g. EventBridge Pipes).

**Single-table design**: a DynamoDB best practice where multiple entity types (users, projects, runs, etc.) coexist in a single table, distinguished by key prefixes. This reduces operational overhead (one table to monitor and backup) and avoids cross-table transactions.

## Useful links

- [DynamoDB documentation](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html)
- [DynamoDB best practices](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/best-practices.html)
- [The DynamoDB Book by Alex DeBrie](https://www.dynamodbbook.com) — the definitive single-table design reference
- [DynamoDB pricing](https://aws.amazon.com/dynamodb/pricing/)
- [PartiQL for DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ql-reference.html) — SQL-like query syntax for one-off queries during development
- [NoSQL Workbench for DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/workbench.html) — free desktop tool for modelling and visualising table designs

## How it applies to PushBackLog

DynamoDB is the primary data store for all PushBackLog application data.

**Why DynamoDB over MongoDB** (given familiarity with Mongo): MongoDB Atlas is excellent, but in a full-AWS context DynamoDB is the better operational fit — zero configuration, native integrations with every other AWS service in the stack (IAM, Lambda, EventBridge, SQS), and no cluster to monitor or scale.

**Tenant isolation at the storage layer**: every item's PK is prefixed with `TENANT#<tenantId>`. It is structurally impossible to query another tenant's items without knowing their `tenantId` and constructing a key that includes it. Isolation is enforced by the key design, not only by application logic.

**GDPR right to erasure**: hard-deleting a tenant's data means deleting all items whose PK begins with `TENANT#<tenantId>`. DynamoDB's `Query` + `BatchWrite` pattern handles this cleanly.

**Access library**: DynamoDB is accessed via [ElectroDB](electrodb.md) — see that page for how entity definitions, queries, and GSIs are managed in code.

**Draft key design**:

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
```

The full access pattern mapping is a prerequisite for finalising the table design. See [architecture notes](../architecture.md#data-model-draft-sketch).
