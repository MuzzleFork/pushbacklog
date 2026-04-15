# AWS SQS + EventBridge + SNS

## What they are

### Amazon SQS (Simple Queue Service)

SQS is a fully managed message queue service. Producers send messages to a queue; consumers poll the queue and process messages. SQS decouples the component that creates work from the component that performs it — if the consumer is slow or temporarily down, messages accumulate safely in the queue rather than being lost.

Two queue types are relevant to PushBackLog:

- **FIFO (First-In-First-Out)**: guarantees ordering and exactly-once processing. Messages are grouped by `MessageGroupId`; within a group, messages are processed in order. If one message fails, subsequent messages in the same group are blocked until it is resolved or moved to the DLQ.
- **Standard**: at-least-once delivery with best-effort ordering. Higher throughput, used where ordering and deduplication are not required.

**Dead-Letter Queue (DLQ)**: a separate queue where messages are automatically moved after `maxReceiveCount` failed processing attempts. DLQ messages represent tasks that need human intervention — they don't block the main queue.

### Amazon EventBridge

EventBridge is a serverless event bus. Services publish events (e.g. "run status changed to failed") and EventBridge routes them to targets (Lambda functions, SQS queues, SNS topics, Step Functions) based on configurable rules. It decouples event producers from consumers — the run service doesn't need to know what happens downstream when a run fails.

EventBridge also supports **scheduled rules** (cron expressions) for periodic tasks without a separate scheduler service.

### Amazon SNS (Simple Notification Service)

SNS is a pub/sub messaging service. A topic can fan out a single message to multiple subscribers simultaneously — SQS queues, Lambda functions, HTTPS endpoints, or email. Used for notification fan-out and webhook delivery.

## Useful links

- [SQS documentation](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
- [SQS FIFO queues explained](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues.html)
- [SQS Dead-Letter Queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
- [EventBridge documentation](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)
- [EventBridge rules and patterns](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rules.html)
- [SNS documentation](https://docs.aws.amazon.com/sns/latest/dg/welcome.html)

## How it applies to PushBackLog

SQS, EventBridge, and SNS together form the async messaging backbone of PushBackLog.

### Run dispatch queue (SQS FIFO)

When a backlog item is approved for execution, the API publishes a message to the FIFO run dispatch queue. A consumer (Node.js Lambda or long-running Fargate task) polls the queue, picks up the message, and starts a Fargate task for the run.

**Key design decision — one `MessageGroupId` per run**: each run message uses `runId` as the `MessageGroupId`. This means a failing run only blocks its own message group, not every other run in the queue. With `maxReceiveCount: 3` and a DLQ attached, a failing run is moved to the DLQ after 3 attempts. The main queue is never permanently stuck.

### Job lifecycle tracking

Every run's queue state (queueMessageId, queuedAt, retryCount, lastError, dlqMessageId) is stored on the `AutopilotRun` DynamoDB item. The in-app Queue Health admin screen queries DynamoDB for runs in `failed` or `dlq` status — no separate polling of SQS required for the UI. Retry actions re-queue a new SQS message and increment `retryCount` on the run record.

### EventBridge event bus

Services publish domain events to a central EventBridge bus:

| Event | Producer | Consumer |
|-------|----------|----------|
| `run.started` | Fargate agent | API → Socket.io broadcast |
| `run.completed` | Fargate agent | API → Socket.io; GitHub webhook |
| `run.failed` | Fargate agent | API → Socket.io; DLQ check |
| `github.pr_merged` | GitHub webhook handler | Backlog service → close item |
| `item.scored` | Refinement service | API → Socket.io broadcast |

### Webhook delivery (SNS + SQS)

Outbound webhook delivery (post-MVP) uses SNS to fan out to per-subscriber SQS queues, giving each subscriber its own retry and DLQ without cross-contamination.
