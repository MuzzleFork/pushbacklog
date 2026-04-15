# Socket.io

## What it is

Socket.io is a library for real-time, bidirectional, event-based communication between a server and clients. It builds on the WebSocket protocol but adds a robust layer on top:

- **Automatic fallback**: if WebSocket is unavailable (corporate proxies, some mobile networks), Socket.io transparently falls back to HTTP long-polling without any change to application code.
- **Auto-reconnection**: clients reconnect automatically after disconnection, with configurable backoff strategies. Connection state is preserved.
- **Rooms and namespaces**: logical groupings of connections. A room can represent a tenant, a project, or a specific run — the server can broadcast an event to all clients in a room without tracking individual socket IDs.
- **Event-driven API**: both server and client emit and listen for named events with typed payloads.
- **Works with React Native**: the `socket.io-client` package works in React Native (via Expo) without modification.

Socket.io is well-established, extensively documented, and has no meaningful competitor for production WebSocket use in Node.js that matches its reliability guarantees.

## Useful links

- [Socket.io documentation](https://socket.io/docs/v4/)
- [Socket.io rooms documentation](https://socket.io/docs/v4/rooms/)
- [socket.io-client for React](https://socket.io/docs/v4/client-installation/)
- [Scaling Socket.io with Redis adapter (for multi-instance deployments)](https://socket.io/docs/v4/redis-adapter/)
- [Socket.io with AWS ECS — sticky sessions consideration](https://socket.io/docs/v4/using-multiple-nodes/)

## How it applies to PushBackLog

Socket.io is the realtime transport layer that pushes live updates to connected web and mobile clients. This is essential because autopilot runs are long-lived async processes — clients must receive status updates without polling.

**Namespace and room structure**:

```
Namespace: /runs
  Room: tenant:{tenantId}           — all run events for a tenant
  Room: run:{runId}                 — events for a specific run (fine-grained)

Namespace: /backlog
  Room: tenant:{tenantId}           — refinement score updates, item status changes

Namespace: /admin
  Room: platform                    — DLQ depth alerts (platform admins only)
```

**Events emitted by the server**:

| Event | Room | Payload |
|-------|------|---------|
| `run:status` | `run:{runId}` | `{ runId, status, updatedAt }` |
| `run:log` | `run:{runId}` | `{ runId, line, timestamp }` |
| `run:completed` | `tenant:{tenantId}` | `{ runId, projectId, prUrl }` |
| `item:scored` | `tenant:{tenantId}` | `{ itemId, score }` |
| `queue:dlq` | `platform` | `{ count, tenantId? }` |

**Authentication**: clients authenticate to Socket.io using the same Clerk JWT used for HTTP requests. The server validates the JWT on the initial handshake and stores the decoded `tenantId` on the socket — clients can only join rooms within their own tenant scope.

**Scaling**: if the API scales to multiple Fargate task instances, the `@socket.io/redis-adapter` (backed by ElastiCache) is required to broadcast events across instances. This is a known upgrade path — the application code does not change, only the adapter configuration.
