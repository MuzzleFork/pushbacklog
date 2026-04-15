# TanStack Router

## What it is

TanStack Router is a fully type-safe, file-based router for React applications. It is the modern successor to React Router for applications that prioritise TypeScript correctness at the routing layer. Every route, its params, and its search parameters are inferred at the type level — mistyping a route name or a query param is a compile error, not a runtime bug.

In file-based mode, TanStack Router scans a `routes/` directory and generates a route tree automatically. The result is a structure where the file system is the source of truth for the application's URL structure — no manually maintained route definition files required.

Key features relevant to PushBackLog:
- **Type-safe route params and search params** — deeply nested routes with complex query strings remain fully typed throughout.
- **Loaders** — data fetching co-located with the route, with type inference flowing from loader → component.
- **Pending UI and error boundaries** — per-route loading and error states without boilerplate.
- **Devtools** — visual route tree inspector and cache viewer during development.

## Useful links

- [TanStack Router documentation](https://tanstack.com/router)
- [File-based routing guide](https://tanstack.com/router/latest/docs/framework/react/guide/file-based-routing)
- [TanStack Router vs React Router comparison](https://tanstack.com/router/latest/docs/framework/react/comparison)
- [TanStack Router Vite plugin](https://tanstack.com/router/latest/docs/framework/react/api/router/vitePluginRouterOptions)

## How it applies to PushBackLog

TanStack Router is the file-based router for the product app (`pushbacklog.app`).

Route file structure will broadly mirror the product's navigation hierarchy, for example:

```
src/routes/
  __root.tsx                   # Root layout (Clerk auth wrapper, nav shell)
  index.tsx                    # Dashboard
  backlog/
    index.tsx                  # Backlog list
    $itemId.tsx                # Single backlog item / refinement view
  projects/
    index.tsx
    $projectId/
      runs/
        index.tsx              # Run history
        $runId.tsx             # Run detail + logs
  admin/
    queue-health.tsx           # Queue management UI
    tenants.tsx                # Platform admin
```

The type-safe search params feature is particularly valuable for the backlog list view (filters, sort order, pagination state) and the queue health admin view (status filters).
