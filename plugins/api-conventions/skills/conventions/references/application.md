# Application layer

The application holds the use cases, split into commands and queries, and the readers' interfaces. It depends on the
domain only.

## One use case per user action, named after the intent

A use case is named after what the user does, in the business vocabulary: `TriggerAlertCommand`, `ResumeAlertQuery`,
`WatchShopQuery`, never a CRUD name (`CreateAlert`, `ReadAlert`) that says what happens to the data but not why. The
same name carries through every layer, so searching for it finds the whole feature:

| Use case              | HTTP route                             | Front service    |
| --------------------- | -------------------------------------- | ---------------- |
| `TriggerAlertCommand` | `triggerAlertRoute` (`POST /alerts`)   | `triggerAlert()` |
| `ResumeAlertQuery`    | `resumeAlertRoute` (`GET /alerts/:id`) | `resumeAlert()`  |

Files are grouped by resource, the suffix telling a command from a query:
`application/use-cases/alert/trigger-alert.command.ts`, `application/use-cases/shop/watch-shop.query.ts`. Everything a
resource can do is then in one folder, rather than split between a `commands/` and a `queries/` tree. A new feature is
named first: finding the name forces clarifying what it does.

## Commands and queries

A light CQRS, with no separate read model:

- **A command** may write, even rarely (authenticating mostly reads, but extends the session). It loads aggregates
  through the repositories, calls their methods and saves them.
- **A query** only reads. On top of the repositories, it may use readers (below).

A query that starts writing becomes a command: it changes suffix and class name.

## Shape of a use case

```ts
export class CancelAlertCommand {
    constructor(private alertRepository: AlertRepository) {}

    execute = async (id: Alert['id'], userId: User['id']) => {
        const now = new Date();

        const alert = await this.alertRepository.findById(id);
        if (!alert) return [null, 'ALERT_NOT_FOUND'] as const;
        if (alert.userId !== userId) return [null, 'ALERT_NOT_OWNED'] as const;

        const [updated, updatedCode] = alert.cancel(now);
        if (updatedCode) return [null, updatedCode] as const;
        await this.alertRepository.save(updated);

        return [updated, null] as const;
    };
}
```

- **A class whose dependencies come through the constructor** (repositories, ports, readers, plain values such as a
  sender address), and a single `execute()` method.
- **No dependency injection container**: the entry point (`index.ts`) instantiates the adapters and passes them to the
  use cases' constructors by hand. It is the only file that knows every concrete class.
- **The clock is read once**, as the first line, and passed to every entity method (see `domain.md`).
- **Parameters are the raw input**, as the presentation received it. Primitives are written `string` or `number`, not
  `User['email']`. `Entity['field']` is only used when the raw input already is the domain's value: an id, a variant
  field (`Transaction['kind']`). A value object or a standard type is received already built by the route's schema:
  `position: Position`, `date: Temporal.PlainDate`.
- **It returns a tuple** and forwards the domain's codes as they are (`if (code) return [null, code] as const;`), adding
  its own: not found, not owned.
- **It checks what its parameters ask together**, which the route can't: a range's ends in order, its length
  (`MONTH_RANGE_INVALID`), answered with a 422. The route only checks that each one can be read.

## What a use case does, and doesn't

- **It orchestrates**: load, call the entities' methods, save, call the ports. Business rules stay in the entities.
- **The one rule it holds is access to a resource** ("is this alert his?", "is he an employee of this shop?"), since it
  is the one holding the resource. Such a failure is a code (`ALERT_NOT_OWNED`), that the route turns into a 403. A
  global role (admin) is checked earlier, by a presentation middleware, since it doesn't depend on any resource.
- **It never calls another use case.** Chained use cases quickly become hard to follow, and the shared part is usually
  accidental: two use cases that look alike today often diverge tomorrow. Duplicating a few lines of orchestration is
  fine. A real shared business rule belongs in an entity, where both use cases get it.
- **An entity method guards its own transitions** (`extend()` refuses an expired session), but a use case deciding what
  it accepts to read may test the fields itself, even when a method tests something close (`ResumeAlertQuery` checks
  the status and expiry rather than calling `Alert.ensureActive()`): the likeness is accidental, and the two may
  diverge.
- **A state the entity defines is read through a predicate**: `isExpired(now)` says whether a session, a registration
  or a password reset expired, and nothing more. The entity's transitions call it to guard themselves
  (`registration.complete()` refuses an expired one), and a query calls it to answer its own code
  (`GetCurrentRegistrationQuery` returns `REGISTRATION_EXPIRED`) or filter (`GetUserSessionsQuery` leaves out the
  expired sessions). A deletion reads, then writes without any method of the entity: refusing an expired one would be
  the use case's check too. "Expired" is then defined once, without the predicate deciding anything for its callers.
- **It takes the entity rather than its id when the caller already has it**: the presentation loads the authenticated
  session and user, so `LogoutCommand` takes the session and `RequestEmailVerificationCommand` takes the user, instead
  of loading them a second time.
- **A request that mustn't reveal whether an account exists does the same work either way**:
  `RequestRegistrationCommand` creates the registration, with its cooldown, whether the email already has an account
  or not, and only the email sent differs (the link, or a reminder that the account exists). The answer, its timing
  and its errors then can't tell the two apart. Generating a token that is never sent costs nothing, and keeps the
  request the same: making it nullable would spread `null` checks and need a partial unique index. The other way
  round, `RequestPasswordResetCommand` creates the request for an unknown email too, and sends a "no account with this
  address" email in the browser's locale, sent with the request since there is no account to take it from.
- **A link proving control of an inbox only does what it was sent for**: a password reset changes the password,
  deletes every session and doesn't sign in, so that the login stays the one way in, and what it asks (a second factor)
  can't be skipped through a reset. A registration does sign in: the account it creates has nothing more to ask.
- **It returns entities, never plain objects**, except a reader's read model (below). To return an entity with related
  data, it adds it with `Object.assign(alert, { shops })`, which keeps the class and its brand while adding the field to
  the type. Spreading it (`{ ...alert, shops }`) would turn it into a plain object, which no longer passes for an
  `Alert`. Turning entities into a response is the presentation's job (presenters).

## Readers

Repositories only return their own aggregate (see `domain.md`). A query displaying data from several aggregates at
once (the active alerts of a shop, each with its user) would then need one request per aggregate, and one showing
totals would load every entity to add them up. A reader is a read interface shaped for that display, answered in a
single request by the infrastructure (a join, an aggregation pipeline):

```ts
export interface ActiveAlertsReader {
    findManyByShopId: (shopId: Shop['id'], now: Date) => Promise<(Alert & { user: User })[]>;
}

// A read model: what the display needs, which no entity is
export type MonthlySummary = Readonly<{
    month: Temporal.PlainYearMonth;
    incomes: number;
    expenses: number;
}>;

export interface MonthlySummariesReader {
    // Only the months with at least one transaction: the client fills in the others
    findManyByUserIdAndMonthRange: (
        userId: Transaction['userId'],
        from: Temporal.PlainYearMonth,
        to: Temporal.PlainYearMonth,
    ) => Promise<MonthlySummary[]>;
}
```

- **Its interface lives in the application** (`application/readers/alert/active-alerts.reader.ts`), not the domain: it
  serves a screen, not a business rule.
- **It returns entities enriched with related ones**, rebuilt with `reconstitute()`, **or a read model** when the
  display needs something no entity is (totals, counts): a `Readonly` type declared next to the interface, typed with
  the domain's values (`Temporal.PlainYearMonth`, branded ids) rather than the store's. Either way, it holds no
  business rule.
- **It returns what the store holds, nothing invented**: a month without transactions has no summary, rather than one
  made of zeros. The client fills in the gaps it shows, and what it receives keeps meaning something (the averages
  count the months received). The interface's comment says so.
- **Only queries use it, never commands**: a command changes an aggregate and must load it through its repository, as
  a whole and on its own.
