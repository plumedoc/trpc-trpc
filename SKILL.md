---
name: "trpc-trpc"
description: "Use when building or consuming a tRPC v11 API in a TypeScript project — defining routers, procedures, context, and middleware on the server, and calling them from a vanilla client, TanStack React Query, or Next.js. Covers the initTRPC builder, input validation, error handling, links, and adapters."
---

# Building and consuming tRPC v11 APIs

tRPC gives you end-to-end typesafe APIs in a TypeScript monorepo with no schemas and no code generation: you write procedures on the server, export the router's _type_, and the client infers everything. Use this when adding a tRPC API, writing procedures, or wiring a client (vanilla, TanStack React Query, or Next.js). It targets **tRPC v11**.

## The non-negotiables (get these right first)

1. **`initTRPC.create()` runs exactly once per backend.** Create `t` in one module and re-export `router`/`procedure` helpers; never call `initTRPC` twice.
2. **Rename `t.procedure` to `publicProcedure`** and build every other procedure from it. This "base procedure" pattern is how auth, logging, and context-narrowing are shared.
3. **Export the router as a `type`, not a value:** `export type AppRouter = typeof appRouter`. The client imports `import type { AppRouter }` — no runtime server code crosses the boundary.
4. **v11 resolvers take a single `opts` argument.** Write `.query((opts) => opts.input)`, not `.query(({ input }, ctx) => ...)`. Destructure `opts.input`, `opts.ctx`. (The two-argument form is v10.)
5. **A transformer must be set on BOTH server and client**, or not at all — TypeScript enforces the match.

## Server: the standard shape

```ts
// trpc.ts — init once
import { initTRPC, TRPCError } from '@trpc/server';

type Context = { user: { id: string } | null };
const t = initTRPC.context<Context>().create();

export const router = t.router;
export const publicProcedure = t.procedure;

// Reusable auth base procedure: narrows ctx.user to non-null downstream.
export const authedProcedure = publicProcedure.use((opts) => {
  if (!opts.ctx.user) throw new TRPCError({ code: 'UNAUTHORIZED' });
  return opts.next({ ctx: { user: opts.ctx.user } });
});
```

```ts
// router.ts — define procedures
import { z } from 'zod';
import { router, publicProcedure, authedProcedure } from './trpc';

export const appRouter = router({
  post: {
    list: publicProcedure.query(() => getPosts()),
    byId: publicProcedure.input(z.string()).query((opts) => getPost(opts.input)),
    create: authedProcedure
      .input(z.object({ title: z.string().min(1) }))
      .mutation((opts) => createPost(opts.ctx.user.id, opts.input)),
  },
});

export type AppRouter = typeof appRouter;
```

- **Queries read, mutations write, subscriptions stream.** Pick by intent.
- **`.input(schema)`** validates before the resolver; the parsed value is `opts.input`. Any standard validator works (Zod, Valibot, ArkType, …). Use `.output(schema)` to guarantee the response shape.
- **Middleware** (`.use()`) must call and return `opts.next()`. Passing `ctx` to `next()` extends and re-types context — this is how a nullable user becomes non-null with no casts. See `references/procedure-cheatsheet.md`.
- **Throw `TRPCError`** with a code; tRPC maps it to the right HTTP status. Full table in `references/error-codes.md`.

## Mounting the server (adapters)

The router is runtime-agnostic; an adapter mounts it. All live under `@trpc/server/adapters/*` and take `{ router, createContext, onError? }`. `createContext` runs once per request and is where you resolve the user. Adapter cheat sheet in `references/adapters-and-links.md`.

- **Standalone Node:** `createHTTPServer` from `adapters/standalone`.
- **Fetch/edge (Cloudflare, Deno, Bun, Vercel Edge, Next.js route handlers):** `fetchRequestHandler` from `adapters/fetch` — the most portable.
- **Express / Fastify / AWS Lambda / WebSocket:** dedicated adapters.

## Client: pick the right integration

- **Vanilla (any runtime, non-React):** `createTRPCClient<AppRouter>({ links: [...] })`. Reads `.query()`, writes `.mutate()`.
- **React (recommended):** `@trpc/tanstack-react-query` — `createTRPCContext<AppRouter>()` gives `TRPCProvider` + `useTRPC()`; feed `trpc.foo.queryOptions(input)` into TanStack's `useQuery`, `trpc.foo.mutationOptions()` into `useMutation`, and `trpc.foo.queryKey()` for invalidation. The classic `@trpc/react-query` (`trpc.foo.useQuery()`) still works but is the older style.
- **Next.js App Router:** the TanStack integration for Client Components + a `fetchRequestHandler` route at `app/api/trpc/[trpc]/route.ts`, and a direct server caller (`createCallerFactory`) to prefetch in Server Components without an HTTP hop.

Every client is configured with a **links** array ending in a terminating link (usually `httpBatchLink`, which batches same-tick calls into one request). `splitLink` routes subscriptions to `httpSubscriptionLink` (SSE) or `wsLink` (WebSocket) while everything else goes over batched HTTP.

## Inferring types elsewhere

Don't redeclare input/output shapes — infer them from the router:

```ts
import type { inferRouterInputs, inferRouterOutputs } from '@trpc/server';
type Inputs = inferRouterInputs<AppRouter>;
type Outputs = inferRouterOutputs<AppRouter>;
```

## Common mistakes to avoid

- Using the **v10 two-argument resolver** signature in a v11 project — it's a single `opts` now.
- **Importing runtime code** from the server file into the client (import `type { AppRouter }` only).
- Calling **`initTRPC` more than once**, or exporting the raw `t` object around your app (export named helpers instead).
- Setting a **transformer on only one side** — the type error is telling you to add it to both.
- Reaching for the classic React hooks when starting fresh — prefer `@trpc/tanstack-react-query`.

For depth on any of these — procedure builder chains, context extension, the full error-code table, links, and adapters — read the bundled references and the docs pages (routers & procedures, context, middleware, error handling, the client integrations).

## Staying current

This skill was generated by plumedoc from `trpc/trpc@340811ba5320637fbaf48fccf3dbfdd258bd34db` on 2026-07-15.
It carries task-level knowledge only. For exhaustive reference, anything outside
the ground it covers, or if `trpc/trpc` has moved past this commit,
consult the live plumedoc docs at https://plumedoc.com/trpc/trpc (and its `llms.txt`), which track the source.
