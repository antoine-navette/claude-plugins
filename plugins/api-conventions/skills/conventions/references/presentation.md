# Presentation layer

The presentation receives requests, calls the use cases and shapes the responses. It depends on the application and the
domain, never on the infrastructure. The examples use Fastify with `fastify-zod-openapi`.

```
presentation/
├── app.ts           # createApp(): Fastify instance, hooks, plugins, error handler, routes
├── server.ts        # startServer(app): listens on the internal port
├── routes/<resource>/<intent>.route.ts
├── middlewares/     # isAuthenticated, isAdmin...
├── constants/       # rate-limits.ts, session-cookie.ts
├── schemas/
│   ├── errors/      # one per error code: alert-not-found.schema.ts, bad-request.schema.ts
│   ├── resources/   # what a presenter sends: alert.schema.ts, shop.schema.ts
│   └── values/      # what several routes read or send: position.schema.ts, bearer-token.schema.ts
└── presenters/
```

## One file per route, named after its use case

```ts
export const cancelAlertRoute: FastifyPluginAsyncZodOpenApi<Options> = async (fastify, opts) => {
    fastify.route({
        method: 'POST',
        url: '/alerts/:id/cancel',
        schema: {
            tags: ['Alert'],
            params: z.strictObject({ id: z.string() }),
            response: {
                200: alertSchema,
                400: badRequestSchema,
                401: unauthorizedSchema,
                403: forbiddenSchema,
                404: alertNotFoundSchema,
                409: alertInactiveSchema,
                429: tooManyRequestsSchema,
                500: internalServerErrorSchema,
            },
        } satisfies FastifyZodOpenApiSchema,
        preHandler: isAuthenticated(opts.authenticateCommand),
        handler: async (request, reply) => {
            const [alert, code] = await opts.cancelAlertCommand.execute(
                request.params.id as Alert['id'],
                request.session.userId,
            );
            if (code) {
                if (code === 'ALERT_NOT_OWNED') {
                    request.log.warn({ code }, 'Forbidden');
                    return reply.status(403).send({ code: 'FORBIDDEN' });
                }
                if (code === 'ALERT_NOT_FOUND') {
                    request.log.warn({ code }, 'Not found');
                    return reply.status(404).send({ code: 'ALERT_NOT_FOUND' });
                }
                if (code === 'ALERT_INACTIVE') {
                    request.log.warn({ code }, 'Conflict');
                    return reply.status(409).send({ code: 'ALERT_INACTIVE' });
                }
                return code satisfies never;
            }

            request.log.info({ alertId: alert.id }, 'Alert cancelled');
            return reply.status(200).send(AlertPresenter.toSchema(alert));
        },
    });
};
```

- **The route, its file and its plugin are named after the use case** (`cancel-alert.route.ts`, `cancelAlertRoute`),
  repeating the resource even though the folder already gives it.
- **URLs stay resource-oriented**: `POST /alerts`, `GET /alerts/:id`, `DELETE /transactions/:id`. An action that isn't
  a plain create, read, update or delete gets its own verb as a `POST` on the resource: `POST /alerts/:id/cancel`,
  `POST /registrations/current/complete`.
- **Something stored with a lifecycle is a resource, named by a noun**, even when it only leads to another one: a
  registration is requested with `POST /registrations`, read with `GET /registrations/current` and finished with
  `POST /registrations/current/complete`, a password reset likewise under `/password-resets`. `current` is the one the
  request's token designates, as `/users/me` is the user the session cookie designates.
- **An action answers with what it produced**, not necessarily the resource it acts on:
  `POST /registrations/current/complete` returns the session it opens, `POST /password-resets/current/complete` a
  `204`, as the request is gone.
- **By default, the session stays the server's business**, never shown to the client: opening and closing it are
  grouped under `/auth` (`POST /auth/login`, `POST /auth/logout`), and the client asks for the user with
  `GET /users/me`.
- **When the application shows its sessions** (the signed-in devices, signing one out from another), the session
  becomes a resource like any other: `POST /sessions` logs in, `GET` and `DELETE /sessions/current` replace
  `/users/me` and the logout, beside `GET /sessions`, `DELETE /sessions/:id` and `DELETE /sessions/others`. The routes
  under `/users/me` (`/users/me/password`) stay, `me` still being the session's user. The use cases keep their names
  (`LoginCommand`, `LogoutCommand`): logging in does more than create a session (it checks the password, later a
  second factor), and `DeleteSessionCommand` is another use case, signing out another device once it is known to be
  the user's. A static segment (`/sessions/current`, `/sessions/others`) is matched before `/sessions/:id`. Not a
  model to take for REST's sake alone: sessions the client never uses are only a resource more to maintain.
- **Every status the route can return is declared**, `400`, `429` and `500` included, so the OpenAPI spec generated
  from the schemas is complete. A response without a body is declared `204: {}`. The generated spec is committed, and
  the frontend generates its types from it.
- **No response is cached by the browser**: an `onSend` hook sets `Cache-Control: no-store` unless the route set its
  own header (a static file). Every response is private and may change at any time, and without it a browser may
  reuse one on its own, by URL only: a `GET /registrations/current` answered for another token, kept even through a
  forced reload.
- **The request's values are read where they are used**, `request.body.email`, `request.params.id`, never destructured
  first: the path says where each value comes from, and a destructuring line adds nothing for a value used once.
  Ids come in as strings and are cast to their branded type when passed to the use case.

## Schemas

- **The request schema only checks the shape** (types, required fields): a failure is a `400`. Business rules belong to
  the entities (see `domain.md`).
- **A request's input is written in its route** (`body`, `params`, `querystring`, `headers`), even a long one: it
  describes what this route receives, and only serves it. What it reuses comes from `schemas/values/`.
- **Each file of `schemas/` belongs to one folder**: `errors/` for an error body, `resources/` for what a presenter
  sends, `values/` for a value several routes read or send, or that is read through a check or a transform (a value
  object, a `Temporal` type, a variant field, a bearer token). A `values/` schema may serve the input only, the output
  only, or both.
- **Every object is a `z.strictObject`**: a key the API doesn't know is a `400`, not silently dropped, as an entity
  refuses a value rather than fixing it. The body, the params and the query are written by our own client, so an
  unknown key there is a bug. Only a route's `headers` stay a `z.object`, with a comment saying why: a request always
  carries headers the route doesn't read (`host`, `user-agent`, `cookie`). The responses strip unknown keys anyway, so
  the input and the output describe the same shape, and the spec doesn't split a shared schema into `X` and `XOutput`.
- **A value object or a standard type is read by its own schema**, which checks what makes the value exist (bounds, a
  real day) and builds it, so the route never holds an unchecked value. It is named after what it produces
  (`emailSchema` gives an `Email`, `plainDateSchema` a `Temporal.PlainDate`). Its `.meta({ id })` comes after the
  `.transform()`, and names the input in the spec.

  ```ts
  export const emailSchema = z
      .string()
      .refine(Email.isValid)
      .transform((value) => new Email(value))
      .meta({ id: 'Email' });
  ```

  The schema checks with the value object's `isValid()`, never a rule of its own: the spec loses the rule, but it is
  written once. Not `z.email()` for an email either: its rule differs, and an email it accepts could make the
  constructor throw.
- **A transform can't describe an output**, so such a value gets a second schema, suffixed `Output`, only when it says
  something once: a format (`plainYearMonthOutputSchema`, the regex of an ISO month) or a shape several responses
  share (`positionOutputSchema`). Otherwise a response writes the base type itself (`email: z.string()`,
  `date: z.iso.date()`). The input is built from the output, so both keep the same format, and the output therefore
  comes first in the file:

  ```ts
  export const positionOutputSchema = z.strictObject({ latitude: z.number(), longitude: z.number() });

  export const positionSchema = positionOutputSchema
      .refine(({ latitude, longitude }) => Position.isValid(latitude, longitude))
      .transform(({ latitude, longitude }) => new Position(latitude, longitude))
      .meta({ id: 'Position' });
  ```

  A value read and sent as is, without a transform (a variant field, an enum), has one schema for both directions.
- **A variant field has one schema**, `z.discriminatedUnion('type', [...])` registered with `.meta({ id })`, shared by
  the requests and the responses. A field sent to a variant that doesn't have it is an unknown key, refused like any
  other.

## Codes become responses

- **Each code of the use case is handled by an `if`, and the block ends with `return code satisfies never;`**: a new
  code returned by the use case fails the build until the route handles it. Codes sharing a response share an `if`
  (`code === 'SHOP_NAME_INVALID' || code === 'PASSWORD_TOO_WEAK'`).
- **The status follows the nature of the failure**:

  | Failure                                          | Status | Response code                                      |
  | ------------------------------------------------ | ------ | -------------------------------------------------- |
  | Malformed request (wrong type, impossible value) | 400    | `BAD_REQUEST`                                      |
  | Not authenticated, session gone                  | 401    | `UNAUTHORIZED`                                     |
  | Resource not accessible to this user             | 403    | `FORBIDDEN`                                        |
  | Resource not found                               | 404    | precise (`ALERT_NOT_FOUND`)                        |
  | State conflict (already used, inactive)          | 409    | precise (`EMAIL_ALREADY_IN_USE`, `ALERT_INACTIVE`) |
  | No longer available (expired)                    | 410    | precise (`ALERT_EXPIRED`)                          |
  | Value breaking a business rule                   | 422    | `UNPROCESSABLE_CONTENT`                            |

- **The response code is chosen by the route, not copied from the use case.** A 422 is always generic: the client
  validates the same rules before sending, so a 422 reveals a client bug, not a user mistake. Codes that would reveal
  too much are merged: an unknown email and a wrong password both answer `CREDENTIALS_INVALID`. That is the only
  reason to merge them, never sparing the client a rare case: a password reset whose email no longer has an account
  answers `USER_NOT_FOUND` rather than passing for an unknown link, and the client decides what to show.
- **Every error body is `{ code }`**, with one Zod schema per code in `schemas/errors/`, holding a literal and
  registered for the spec (`.meta({ id })`).
- **The global error handler only maps framework errors** by their `statusCode` (400 for a malformed body or a failed
  schema, 413, 415, 429), with one `if` per status, then falls back to a 500 that logs the error. Business codes never
  reach it. The not-found handler answers `404 ROUTE_NOT_FOUND`.

## Presenters

```ts
export const AlertPresenter = {
    toSchema: (alert: Alert): AlertSchema => ({
        id: alert.id,
        shopIds: [...alert.shopIds],
        expiresAt: alert.expiresAt.toISOString(),
        // ...every field
    }),
};
```

No entity is sent as is, nor a reader's read model: a presenter converts it explicitly, field by field, into the schema
of `schemas/resources/` it is named after. Response schemas declare dates as strings (`z.iso.datetime()`, or
`z.iso.date()` for a calendar day), so the presenter converts them itself instead of leaving it to JSON serialization,
and the response is validated against what is actually sent.

A sub-object is copied field by field too, never passed as is, and a variant field goes through a condition on its
`type`:

```ts
preferences: { locale: user.preferences.locale, currency: user.preferences.currency },
kind:
    transaction.kind.type === 'income'
        ? { type: 'income' }
        : { type: 'expense', category: transaction.kind.category },
```

TypeScript only flags extra keys on an object written literally: a sub-object passed as is would carry whatever it holds
at runtime, and the response would rely on its schema to catch it. Nothing sensitive can go out unless a presenter
writes it.

A response adding a related resource extends the resource's schema in the route, and builds the body from both
presenters:

```ts
response: {
    200: sessionSchema.extend({ user: userSchema }),
},
// ...
return reply.status(200).send({ ...SessionPresenter.toSchema(session), user: UserPresenter.toSchema(session.user) });
```

The resource's own schema stays without it, so a list (`GET /sessions`) doesn't repeat the same user in every item, and
the extended shape is the answer of those routes, not a resource with a file of its own.

## Authentication

- **An opaque random token in a cookie**, not a JWT: a session can then be revoked at once (logout, ban), which a
  signed token can't before it expires. The cookie is `HttpOnly`, `Secure` (browsers treat `http://localhost` as a
  secure context, so development works too), `SameSite=Strict`, path `/`.
- **Only the token's hash is stored** (SHA-256 through a `TokenHasher` port), never the token itself: a copy of the
  database then can't be used to act as anyone. This holds for every token the server only has to verify (sessions,
  registration links, password reset). The clear token only exists in the cookie, the link, and in memory.
- **A token is a credential, sent in the `Authorization: Bearer` header**, never in the URL nor in the body. The reverse
  proxy's access logs and the API's request logs keep URLs, and they travel further (a log service); no log keeps the
  headers, and the logger masks `authorization` (`redact: ['headers.authorization', '*.headers.authorization']`) in
  case one ever does. A read is then a real `GET` (`GET /registrations/current`), and an action keeps its data alone in
  the body (`POST /registrations/current/complete` with `{ password }`), as a signed-in request keeps the session in
  its cookie. The header is read by `bearerTokenSchema`, in `schemas/values/`, which only checks the shape
  (`z.string().startsWith('Bearer ')`, a missing or malformed header being a `400`) and drops the prefix, so the route
  passes `request.headers.authorization` to the use case as is. The use case answers an unknown token with its
  not-found code. A link sent by email puts the token in the fragment
  (`/register/complete#<token>`), which browsers never send, and the web page reads it there.
- **The session carries its token and its user on the fly**: `AuthenticateCommand`, `LoginCommand` and
  `RegisterCommand` all return `Object.assign(session, { token, user })`, rather than the session, the token and the
  user side by side. The same shape then flows everywhere, and `reply.setSessionCookie(session)` reads what it needs
  from it.
- **Any entity whose token is only stored hashed carries it the same way**, once generated:
  `Object.assign(registration, { token })`, typed `Registration & { token: string }`, down to the ports
  (`EmailSender.sendRegistration(registration)`), rather than a token passed beside the entity.
- **The `isAuthenticated` preHandler** reads the cookie and calls `AuthenticateCommand`. It answers `401 UNAUTHORIZED`
  itself for any failure (no cookie, unknown or expired session, deleted user), sets `request.session`, replaces
  `request.log` with a child logger carrying `{ session: { id, userId } }`, and renews the cookie, since sessions
  slide.
  `request.session` is declared on every request (a Fastify limitation): reading it in a route without the preHandler
  fails at runtime.
- **A global role** (admin) is checked by another preHandler placed after it. Access to one resource is checked by the
  use case (see `application.md`).

## Rate limiting

```ts
// constants/rate-limits.ts
export const GLOBAL_RATE_LIMIT = { max: 60, timeWindow: '1 minute' } satisfies RateLimitOptions;
export const PASSWORD_CHECK_RATE_LIMIT = { max: 6, timeWindow: '1 minute' } satisfies RateLimitOptions;
export const EMAIL_SENDING_RATE_LIMIT = { max: 6, timeWindow: '1 hour' } satisfies RateLimitOptions;

// In the route
url: '/auth/login',
config: { rateLimit: PASSWORD_CHECK_RATE_LIMIT },
```

- **The client's IP is the first public address from the right of `X-Forwarded-For`**:
  `trustProxy: 'loopback, linklocal, uniquelocal'`, never `true`. Every proxy appends the address that connected to
  it, and anything further left was written by the client: with `true`, Fastify reads the leftmost one, and a client
  escapes every limit by sending a new `X-Forwarded-For` with each request. The private addresses are the project's own
  proxies (the frontend's nginx, a tunnel), so no hop count to keep in step with the chain, and no header of a given
  provider (`CF-Connecting-IP`). The proxies append (`$proxy_add_x_forwarded_for`), never replace. A public proxy
  reaching the server without a tunnel (a CDN in front of an exposed nginx) needs its ranges added to the list.
- **A global limit per IP, and a tighter one on the routes that check a password or send an email**: the login and
  the password change, where passwords get guessed, the requests of a registration or reset link, which write to any
  address (a cooldown per email protects one mailbox, not a thousand from one IP). The routes behind a link's token
  keep the global limit, as a random token can't be guessed, and so do the reads, so that a reload never blocks. A
  route's limit replaces the global one and counts apart.
- **The values depend on the project**, and sit together in `constants/rate-limits.ts`: a minute's window for a
  password, where one mistypes a few times in a row, an hour's for emails, as nobody asks for many. A project used
  behind shared IPs (an event's network, a company's) needs them higher.
- **A per-email limit on the login** (against many IPs trying the same account) only counts the failures and stays
  loose, or anyone could lock the real user out by typing their email in a loop.

## Logs

- **Every outcome is logged where the response is sent**, right above `reply.send()`:
  - an expected failure logs a `warn` with the status's generic message (`'Not found'`, `'Conflict'`) and the precise
    `{ code }`;
  - a successful write logs an `info` naming the business event (`'Alert cancelled'`, `'User registered'`) with the ids
    involved. A successful read logs nothing more than the access log.
- **Messages are fixed strings**, never interpolated: the varying parts go in fields, so logs can be searched and
  grouped.
- **The resource the log is about comes first** among the fields (`{ alertId, shopId }`, `{ id, userId }`).
- **Who makes the request is grouped under `session`**, written once by the child logger: the request's session and
  its user belong together, and the fields of each log stay free for what it acts on. Signing out another device logs
  `{ sessionId }` beside `session.id`, deleting a user would log `{ userId }` beside `session.userId`, with no prefix to
  tell them apart.
- **One access log per request**, in an `onResponse` hook: method, URL, route, status, duration, IP and user agent.
  Fastify's own request logs are disabled.
- **Every request has an id**, a random UUID generated by the server, bound to every log of the request and echoed
  back in a `request-id` response header, so a client can report it.
- **When a route authenticates the user itself** (login, register), it replaces `request.log` with the same child
  logger as `isAuthenticated`, so the access log carries the ids too.
