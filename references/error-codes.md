# tRPC error codes

Throw errors with `new TRPCError({ code, message?, cause? })`. tRPC maps each code to an HTTP status automatically. Input-validation failures throw `BAD_REQUEST` for you; uncaught non-`TRPCError` exceptions become `INTERNAL_SERVER_ERROR`.

## Code → HTTP status

| Code                     | HTTP | When                                                              |
| ------------------------ | ---- | ---------------------------------------------------------------- |
| `PARSE_ERROR`            | 400  | Invalid JSON / could not parse the request.                      |
| `BAD_REQUEST`            | 400  | Client error, incl. input validation failures.                  |
| `UNAUTHORIZED`           | 401  | Missing or invalid authentication credentials.                  |
| `PAYMENT_REQUIRED`       | 402  | Payment is required to access the resource.                     |
| `FORBIDDEN`              | 403  | Authenticated but not allowed.                                  |
| `NOT_FOUND`              | 404  | Resource does not exist.                                        |
| `METHOD_NOT_SUPPORTED`   | 405  | Method not supported by the target resource.                    |
| `TIMEOUT`                | 408  | Server is closing an unused connection.                         |
| `CONFLICT`               | 409  | Conflicts with the current state of the resource.               |
| `PRECONDITION_FAILED`    | 412  | Access denied by a precondition.                                |
| `PAYLOAD_TOO_LARGE`      | 413  | Request entity exceeds server limits.                           |
| `UNSUPPORTED_MEDIA_TYPE` | 415  | Unsupported payload format.                                     |
| `UNPROCESSABLE_CONTENT`  | 422  | Correct shape, but the server could not process it.             |
| `PRECONDITION_REQUIRED`  | 428  | A required precondition header is missing.                      |
| `TOO_MANY_REQUESTS`      | 429  | Rate limit exceeded.                                            |
| `CLIENT_CLOSED_REQUEST`  | 499  | Client closed the connection before the response finished.      |
| `INTERNAL_SERVER_ERROR`  | 500  | Unspecified server error.                                       |
| `NOT_IMPLEMENTED`        | 501  | Functionality not supported.                                    |
| `BAD_GATEWAY`            | 502  | Invalid response from an upstream server.                       |
| `SERVICE_UNAVAILABLE`    | 503  | Server not ready to handle the request.                         |
| `GATEWAY_TIMEOUT`        | 504  | No timely response from an upstream server.                     |

## Throwing

```ts
import { TRPCError } from '@trpc/server';

throw new TRPCError({
  code: 'FORBIDDEN',
  message: 'You are not a member of this organization', // optional; sent to client
  cause: err, // optional; kept server-side, not serialized to the client
});
```

## Reading the HTTP status from an error

```ts
import { getHTTPStatusCodeFromError } from '@trpc/server/http';

if (cause instanceof TRPCError) {
  const status = getHTTPStatusCodeFromError(cause); // e.g. 403
}
```

## Client-side error payload

A failed call rejects with an error whose `data` carries the code and status:

```ts
{
  message: string;
  data: {
    code: 'FORBIDDEN';    // the tRPC code
    httpStatus: 403;      // the HTTP status
    path?: string;        // e.g. 'org.addMember'
    stack?: string;       // present only when isDev is true
  }
}
```

## Global shaping

- **`errorFormatter`** (on `initTRPC.create()`) reshapes every error before it leaves the server — e.g. attach `error.cause instanceof ZodError ? error.cause.flatten() : null` so the client gets typed per-field messages.
- **`onError`** (an adapter option) is the central hook for logging/alerting on every failed request.
- **`isDev`** controls whether `data.stack` is included; it defaults to `process.env.NODE_ENV !== 'production'`. Override via `initTRPC.create({ isDev: false })`.
