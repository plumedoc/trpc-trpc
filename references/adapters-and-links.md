# Adapters & links reference

## Server adapters

All under `@trpc/server/adapters/*`. Each takes `{ router, createContext, onError? }`; `createContext` runs once per request.

| Runtime / framework                          | Import                                 | Entry point                          |
| -------------------------------------------- | -------------------------------------- | ------------------------------------ |
| Standalone Node HTTP                         | `adapters/standalone`                  | `createHTTPServer` / `createHTTPHandler` |
| Express                                      | `adapters/express`                     | `createExpressMiddleware`            |
| Fastify                                      | `adapters/fastify`                     | `fastifyTRPCPlugin`                  |
| Fetch / edge (Cloudflare, Deno, Bun, Vercel Edge, Next.js) | `adapters/fetch`         | `fetchRequestHandler`                |
| AWS Lambda                                   | `adapters/aws-lambda`                  | `awsLambdaRequestHandler`            |
| WebSockets (subscriptions)                   | `adapters/ws`                          | `applyWSSHandler`                    |
| Next.js Pages Router API route               | `adapters/next`                        | `createNextApiHandler`              |

The `createContext` argument type is adapter-specific (it carries that runtime's request object), e.g. `CreateHTTPContextOptions`, `CreateNextContextOptions`, `FetchCreateContextFnOptions`. The router and procedures are identical across every adapter.

### Fetch handler (portable / Next.js App Router)

```ts
import { fetchRequestHandler } from '@trpc/server/adapters/fetch';

const handler = (req: Request) =>
  fetchRequestHandler({
    endpoint: '/api/trpc',
    req,
    router: appRouter,
    createContext: () => createContext({ headers: req.headers }),
  });
export { handler as GET, handler as POST }; // in app/api/trpc/[trpc]/route.ts
```

## Client links

Import from `@trpc/client`. The `links` array runs in order on request and in reverse on response, and must end in a **terminating** link.

| Link                    | Terminating? | Use                                                    |
| ----------------------- | ------------ | ------------------------------------------------------ |
| `httpBatchLink`         | yes          | Default. Batches same-tick calls into one HTTP request.|
| `httpBatchStreamLink`   | yes          | Batches and streams responses as they resolve.         |
| `httpLink`              | yes          | One request per call, no batching.                     |
| `httpSubscriptionLink`  | yes          | Subscriptions over Server-Sent Events (SSE).           |
| `wsLink`                | yes          | Queries/mutations/subscriptions over a WebSocket.      |
| `splitLink`             | no           | Route each operation to one of two chains.             |
| `loggerLink`            | no           | Log operations & results (development).                |
| `retryLink`             | no           | Retry failed operations by policy.                     |

### Typical chains

Batched HTTP with logging:

```ts
links: [loggerLink(), httpBatchLink({ url: '/api/trpc' })];
```

Subscriptions over SSE, everything else batched:

```ts
links: [
  splitLink({
    condition: (op) => op.type === 'subscription',
    true: httpSubscriptionLink({ url: '/api/trpc' }),
    false: httpBatchStreamLink({ url: '/api/trpc' }),
  }),
];
```

### Transformers

If you set `transformer` on `initTRPC.create()`, set the **same** transformer on each terminating link (`httpBatchLink({ url, transformer })`). TypeScript enforces the match.
