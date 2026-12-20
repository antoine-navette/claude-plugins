# API access

## Generated types

`types.gen.ts` is generated from the API's OpenAPI spec (`openapi-typescript`, through an `api:generate` script). It
describes every route: URL, parameters, body, and each response with its status. The HTTP client uses it to type every
call, so an unknown URL, an incomplete body or an unknown error code doesn't compile.

Both the spec and the generated types are committed. After adding, removing or changing a route on the API, regenerate
the spec there, then the types here. The CI fails when either no longer matches the code.

## The HTTP client

`config/http.ts` exports a single `openapi-fetch` client, typed with the generated `paths`, on `/api` (the same origin).
Besides calling the API, it:

- **aborts a request after 10 seconds**, so that a bad network ends in an error instead of an endless wait;
- **treats any response that isn't JSON as an unreachable API** (except a `204`): a proxy's error page during a restart
  carries no error code, so it is reported like a network failure.

It stays about transport: what the API's answers mean is up to the services.

## Services

```ts
export const login = async (email: string, password: string) => {
    const [data, code] = await request(http.POST('/auth/login', { body: { email, password } }));
    if (code) return [null, code] as const;

    return [UserMapper.toEntity(data), null] as const;
};

export const logout = async () => {
    const [, code] = await request(http.POST('/auth/logout'));
    return code;
};
```

- **One function per API route**, named like the route and the use case behind it (`login`, `getUserTransactions`,
  `verifyEmail`), grouped by resource in `services/<resource>.ts`. Plain functions: they hold no state, and the client
  is a module, so a class would only group them.
- **The same result format as the API**: `[value, null]` or `[null, code]`, or `'CODE' | null` when there is no value,
  never both nor neither. The code is the API's error code, typed from the spec for that very route, plus
  `NETWORK_ERROR` when the request doesn't complete (network, timeout, non-JSON response).
- **The service converts both ways**: it takes arguments in the entities' types and converts them for the request, and
  maps the response into entities. Pages never see the generated types.

### `request()`

Every service goes through `services/helpers/request.ts`, which takes the client's call and turns it into
`[data, null] | [null, code]`, the service mapping the data itself:

- **a call that doesn't complete** becomes `NETWORK_ERROR`;
- **an `UNAUTHORIZED` code is never returned**: the session is gone, so it calls the callback the session provider
  registers (see `session-and-errors.md`), and its promise never settles. The provider sets the user to `null`, the
  guards redirect, and the page awaiting the result is unmounted. Returning the code would let that page react to it
  (show an error, store a state) after the sign-out already took over. The code is checked, not the status: a `401` on
  login means wrong credentials, not a lost session.

It is typed so that the code stays precise for each route, without `UNAUTHORIZED`. TypeScript can't infer it from
`openapi-fetch`'s union of data or error, so `request()` takes a looser type, with two casts inside, in this one
place. Its return type is written in full rather than through an alias, so that the editor shows it expanded.

```ts
let unauthorizedCallback: (() => void) | null = null;

// Registered by the session provider, which signs the user out
export const onUnauthorized = (callback: () => void) => {
    unauthorizedCallback = callback;

    return () => {
        unauthorizedCallback = null;
    };
};

export const request = async <T, E extends { code: string }>(
    // Looser than openapi-fetch's union of data or error, from which TypeScript would infer T and E with undefined
    call: Promise<{ data?: T; error?: E }>,
): Promise<readonly [T, null] | readonly [null, Exclude<E['code'], 'UNAUTHORIZED'> | 'NETWORK_ERROR']> => {
    const result = await call.catch(() => null);
    if (!result) return [null, 'NETWORK_ERROR'];

    // openapi-fetch sets exactly one of them, which the loose type above no longer says
    if (!result.error) return [result.data as T, null];

    // Comparing a generic code doesn't narrow its type, hence the cast
    const code = result.error.code;
    if (code !== 'UNAUTHORIZED') return [null, code as Exclude<E['code'], 'UNAUTHORIZED'>];

    unauthorizedCallback?.();
    return new Promise<never>(() => {});
};
```

Since that promise never settles, a route that can answer `UNAUTHORIZED` is only called from a screen the guards would
leave: on a public route, the API never sends it.

## Entities and mappers

```ts
export type User = Readonly<{
    id: string;
    email: string;
    createdAt: Date;
    updatedAt: Date;
}>;

export const UserMapper = {
    toEntity: (schema: components['schemas']['User']): User => ({
        id: schema.id,
        email: schema.email,
        createdAt: new Date(schema.createdAt),
        updatedAt: new Date(schema.updatedAt),
    }),
};
```

- **Entities are `Readonly` types, not classes**: they hold no logic, and plain objects fit React, where state is
  replaced rather than mutated and spreading or copying a class instance would lose its methods.
- **They differ from the API's schemas where the API's format isn't the one to work with**, dates first: the API sends
  ISO strings, the entities hold `Date`s. A raw format the API keeps as received is read the same way: a session's
  User-Agent becomes `browser`, `os` and `deviceType` in the mapper (with a library such as Bowser), so the page
  shows "Firefox on Linux" without knowing a User-Agent exists, and the library stays in one file.
- **A mapper converts a schema into an entity**, field by field, once, in the services. Sub-objects too, a variant
  through a condition on its `type`: never passed as is, so the entity holds nothing the mapper didn't write.
