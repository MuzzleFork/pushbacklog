# Fastify + @fastify/autoload

## What they are

**Fastify** is a high-performance web framework for Node.js. It is the fastest Node.js HTTP framework in independent benchmarks, but its more important characteristics for production use are:

- **Schema-based validation**: routes declare JSON Schema for request payloads, query params, and responses. Fastify validates inputs automatically and serialises outputs faster than `JSON.stringify` by pre-compiling schemas.
- **Plugin architecture**: everything (routes, middleware, decorators, data sources) is encapsulated in plugins with scope isolation. A plugin's registered decorators and hooks are only visible to routes registered within it — this makes large codebases organise cleanly without global state pollution.
- **First-class TypeScript support**: Fastify ships TypeScript types that flow through schema definitions, making request handler types inferred from declared schemas.
- **Ecosystem**: official plugins for authentication (`@fastify/jwt`), CORS (`@fastify/cors`), rate limiting (`@fastify/rate-limit`), static files, and more.

**`@fastify/autoload`** is the official Fastify plugin for file-based routing. It recursively scans a directory, loading every `.ts` file as a Fastify plugin. Files are registered as routes based on their path in the file system. This removes manually maintained route definition files entirely — the directory structure is the routing configuration.

## Useful links

- [Fastify documentation](https://fastify.dev/docs/latest/)
- [Fastify benchmarks](https://fastify.dev/benchmarks/)
- [@fastify/autoload GitHub](https://github.com/fastify/fastify-autoload)
- [Fastify TypeScript guide](https://fastify.dev/docs/latest/Reference/TypeScript/)
- [Fastify plugin system explained](https://fastify.dev/docs/latest/Reference/Plugins/)

## How it applies to PushBackLog

Fastify + `@fastify/autoload` is the HTTP framework for the PushBackLog backend API.

**File-based route structure**:

```
src/routes/
  health.ts                    # GET /health
  tenants/
    index.ts                   # GET /tenants
    _tenantId/                 # Prefix param — /tenants/:tenantId
      projects/
        index.ts               # GET /tenants/:tenantId/projects
        _projectId/
          backlog/
            index.ts           # GET + POST /tenants/:tenantId/projects/:projectId/backlog
          runs/
            index.ts
            _runId/
              index.ts
              retry.ts         # POST /tenants/:tenantId/projects/:projectId/runs/:runId/retry
  admin/
    queue.ts                   # GET /admin/queue — queue health (platform admin only)
```

**Schema validation**: every route declares input and output schemas. Fastify rejects malformed requests before they reach business logic — a clean boundary enforcement layer in addition to TypeScript's compile-time checks.

**JWT authentication**: `@fastify/jwt` verifies Clerk-issued JWTs on every protected route. The decoded payload (including `tenantId` and `role`) is attached to the request object and used in all downstream authorisation checks.

**Rate limiting**: `@fastify/rate-limit` applied globally with tighter limits on public endpoints (auth callback, webhook ingestion).
