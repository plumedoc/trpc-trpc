# Procedure & middleware cheat sheet

Quick reference for the tRPC v11 procedure builder. All examples assume `t = initTRPC.context<Context>().create()` and `publicProcedure = t.procedure`.

## Builder methods

| Method            | Purpose                                                                 |
| ----------------- | ----------------------------------------------------------------------- |
| `.input(schema)`  | Validate & type the input. Chainable to merge schemas.                  |
| `.output(schema)` | Validate & type the return value.                                       |
| `.use(mw)`        | Add middleware. Runs in order; must call and return `opts.next()`.      |
| `.meta(meta)`     | Attach typed metadata (read in middleware via `opts.meta`).             |
| `.query(fn)`      | Finalize as a read procedure.                                           |
| `.mutation(fn)`   | Finalize as a write procedure.                                          |
| `.subscription(fn)` | Finalize as a stream (WebSocket or SSE transport).                    |

The builder is **immutable**: each call returns a new builder, so base procedures can be defined once and specialized repeatedly.

## Resolver `opts` (v11)

Every resolver and middleware receives one `opts` object:

| Field         | Available in | Meaning                                            |
| ------------- | ------------ | -------------------------------------------------- |
| `opts.input`  | resolver, mw after `.input()` | The validated input.              |
| `opts.ctx`    | everywhere   | The request context.                               |
| `opts.next`   | middleware   | Invoke the next middleware/resolver.               |
| `opts.path`   | middleware   | The procedure path, e.g. `'user.byId'`.            |
| `opts.type`   | middleware   | `'query' | 'mutation' | 'subscription'`.           |
| `opts.meta`   | middleware   | Metadata attached via `.meta()`.                   |

## Middleware patterns

**Guard + narrow context** (the most important pattern):

```ts
const authedProcedure = publicProcedure.use((opts) => {
  if (!opts.ctx.user) throw new TRPCError({ code: 'UNAUTHORIZED' });
  return opts.next({ ctx: { user: opts.ctx.user } }); // user now non-null downstream
});
```

**Timing / logging** (inspect the result without try/catch):

```ts
const timed = publicProcedure.use(async (opts) => {
  const start = Date.now();
  const result = await opts.next();
  const durationMs = Date.now() - start;
  console.log(opts.type, opts.path, durationMs, result.ok ? 'ok' : 'error');
  return result;
});
```

**Input-aware middleware** (added after `.input()` so it can read `opts.input`):

```ts
const orgProcedure = authedProcedure
  .input(z.object({ organizationId: z.string() }))
  .use((opts) => {
    const org = findMembership(opts.ctx.user, opts.input.organizationId);
    if (!org) throw new TRPCError({ code: 'FORBIDDEN' });
    return opts.next({ ctx: { organization: org } });
  });
```

## Type inference helpers

```ts
import type { inferRouterInputs, inferRouterOutputs } from '@trpc/server';

type Inputs = inferRouterInputs<AppRouter>;
type Outputs = inferRouterOutputs<AppRouter>;
type CreatePostInput = Inputs['post']['create'];
```

## Server-side caller

Invoke procedures without HTTP (tests, scripts, cross-procedure calls):

```ts
const createCaller = t.createCallerFactory(appRouter);
const caller = createCaller({ user: { id: 'u1' } }); // you supply the context
await caller.post.list();
```
