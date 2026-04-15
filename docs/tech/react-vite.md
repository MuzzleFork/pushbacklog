# React + Vite

## What they are

**React** is a JavaScript library for building user interfaces through composable, reusable components. It uses a virtual DOM to efficiently update only the parts of the page that change, making complex interactive UIs practical to build and maintain. React is not a full framework — it handles the view layer only, leaving routing, data fetching, and state management to be composed from the ecosystem.

**Vite** is a frontend build tool and development server. Its defining characteristic is near-instant startup and hot module replacement (HMR) regardless of project size. Unlike Webpack-based tooling that bundles the entire app before serving it, Vite leverages native ES modules in the browser during development — meaning it only processes the file you're actually editing. For production it uses Rollup under the hood to produce optimised bundles.

Together, React + Vite is the dominant choice for building modern single-page applications (SPAs) with TypeScript. It offers the fastest developer experience in the React ecosystem without the constraints of a full meta-framework.

## Useful links

- [React documentation](https://react.dev)
- [Vite documentation](https://vitejs.dev)
- [Vite + React getting started guide](https://vitejs.dev/guide/)
- [React DevTools browser extension](https://react.dev/learn/react-developer-tools)
- [awesome-vite — plugins and resources](https://github.com/vitejs/awesome-vite)

## How it applies to PushBackLog

The product app (`pushbacklog.app`) is a React + Vite SPA. It runs entirely in the browser after the initial load, communicating with the backend API and the Socket.io realtime layer.

**Why a SPA rather than a server-rendered framework (Next.js etc.)**:
- The product app is behind authentication — there is no SEO requirement. Server rendering's primary benefit is irrelevant here.
- Rich interactive UI (backlog refinement, live run status, queue health dashboards) benefits from React's component model without the complexity of hydration or server/client code boundaries.
- Vite's HMR keeps developer iteration tight; a Vite build is trivially deployable to CloudFront + S3 as static assets.

The marketing site (`pushbacklog.com`) is a separate application and may use a different framework optimised for SEO (Astro or Next.js). React + Vite is specifically the choice for the authenticated product.
