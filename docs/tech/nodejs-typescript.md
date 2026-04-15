# Node.js + TypeScript

## What they are

**Node.js** is a JavaScript runtime built on Chrome's V8 engine that allows JavaScript to run outside the browser — on a server, in a build pipeline, or in a CLI tool. It uses an event-driven, non-blocking I/O model which makes it efficient for I/O-heavy workloads (API servers, message queue consumers, webhook handlers) without the complexity of multi-threaded programming.

**TypeScript** is a strongly-typed superset of JavaScript developed by Microsoft. It adds a static type system that compiles away to plain JavaScript. The type system catches bugs before runtime, enables confident refactoring, powers IDE autocompletion, and serves as live, executable documentation for API shapes and data structures.

Together, Node.js + TypeScript is the dominant choice for building backend services where the same team is also writing a JavaScript/TypeScript frontend — it eliminates context-switching between languages, allows types to be shared across the entire stack, and has the broadest ecosystem of any backend runtime.

## Useful links

- [Node.js documentation](https://nodejs.org/en/docs)
- [TypeScript documentation](https://www.typescriptlang.org/docs/)
- [TypeScript handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [tsx — TypeScript execution for Node.js (no compile step in dev)](https://github.com/privatenumber/tsx)
- [tsconfig reference](https://www.typescriptlang.org/tsconfig)

## How it applies to PushBackLog

Node.js + TypeScript is the backend runtime for all PushBackLog services. The primary benefits in this context:

**Full-stack type sharing**: TypeScript types for API request/response shapes, backlog item structures, persona definitions, and run status enums are defined once and imported by the backend, web frontend, and mobile app via shared packages in the monorepo.

**SQS consumer workers**: Node.js is well-suited to long-running queue consumer processes. The autopilot run dispatcher is a Node.js process that polls SQS, processes messages, and dispatches Fargate tasks.

**Lambda functions**: EventBridge rules trigger short-lived Lambda functions (e.g. GitHub webhook handler, Clerk webhook sync, DLQ alarm handler). These are Node.js 22.x runtime with TypeScript compiled by SST's build pipeline.

**Runtime version**: Node.js LTS (currently 22.x). All Lambda functions and Fargate container images use the same major version to eliminate runtime inconsistencies.
