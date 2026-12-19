# Structure

A React application built with Vite, talking only to its own origin: `/api` is proxied to the API by Vite in
development and by nginx in production. The priority is that the code reads easily, not that it anticipates needs that
don't exist yet.

## Folders

```
src/
├── config/        # http.ts: the HTTP client (openapi-fetch)
├── services/      # one function per API route: auth.ts, transaction.ts...
│   ├── helpers/   # what every service goes through: request.ts
│   └── types/     # what they return besides entities: ErrorCode.ts
├── entities/      # the types pages work with: User.ts, Transaction.ts
├── value-objects/ # values the frontend creates too, with their logic: CalendarDate.ts, Email.ts
├── mappers/       # API schema -> entity: UserMapper.ts
├── contexts/      # AuthContext.ts: the context and its useAuth() hook
├── providers/     # AuthProvider.tsx: loads the session, provides it
├── guards/        # AuthGuard, AdminGuard
├── pages/         # one per route: LoginPage.tsx, TransactionsPage.tsx, ErrorPage.tsx
├── modals/        # one per modal, opened from a page: UpsertTransactionModal.tsx
├── components/    # pieces several screens reuse: Modal (the frame every modal uses), Navbar
├── hooks/         # reusable technical logic: useLocale, useCountdown
├── translations/  # one file per language: en.ts (the reference), fr.ts
├── constants/     # values several files share, only once they do
├── App.tsx        # routes and guards
├── routes.ts      # the pages' URLs: read from their params, built for links
└── main.tsx       # router, providers, App
```

Folders are named after the role of what they hold, since in React almost everything is a component: a page, a modal,
a guard and a button are all components, and `components/` alone would say nothing about any of them.

Data flows in one short path: a page calls a service, which calls the HTTP client and maps the response into entities.
Pages never see `fetch`, the HTTP client nor the types generated from the API (see `api-access.md`).

## A page holds its own state

```tsx
const TransactionsPage = () => {
    const [state, setState] = useState<
        | { status: 'loading' }
        | { status: 'error'; code: ErrorCode }
        | { status: 'success'; transactions: Transaction[] }
    >({ status: 'loading' });

    useEffect(() => {
        let ignore = false;

        const load = async () => {
            const [transactions, code] = await getUserTransactions();
            // A response arriving after the page moved on (e.g. another month) is dropped
            if (ignore) return;
            if (code) return setState({ status: 'error', code });

            setState({ status: 'success', transactions });
        };

        void load();
        return () => {
            ignore = true;
        };
    }, []);

    return (
        <>
            {/* The title, the navigation: everything that doesn't depend on the request */}
            {state.status === 'loading' && <p>{t.common.loading}</p>}
            {state.status === 'error' && <p>{t.errors.messages[state.code]}</p>}
            {state.status === 'success' && /* what does */}
        </>
    );
};
```

- **The page holds its state in a `useState` with a `status`**, a union where each status carries exactly the data it
  has: no `isLoading` and `error` booleans that can contradict each other, no data that may be `undefined`. The union
  is written inline in the `useState`, not as a separate type used once.
- **It calls the services directly** and decides what to show, top to bottom, in one file. Understanding a screen means
  opening one file.
- **What doesn't depend on the request is shown right away**: the title, the navigation, the links. Only the part that
  does waits or shows the error, so a failed request never takes the rest of the screen with it. Data that only
  completes a page (each month's savings on the year's cards) never blocks it: the page works without it, and shows it
  once loaded. `ErrorPage` is for a page that can't exist (a URL that isn't a month), not for a failed load.
- **A page may be long.** A long page that reads top to bottom is better than ten files each used once.

## A modal is a screen too

A modal has its own form, its own submission with its loading and error, its own rules: it is a screen opened from a
page, not a piece of it. So it gets its own file in `modals/`, even when only one page opens it.

```tsx
// In the page: one state for every modal it can open, since only one is open at a time
const [modal, setModal] = useState<
    | { status: 'closed' }
    | { status: 'upsert'; transaction: Transaction | null }
    | { status: 'delete'; transaction: Transaction }
>({ status: 'closed' });

{modal.status === 'upsert' && (
    <UpsertTransactionModal
        transaction={modal.transaction}
        onClose={() => setModal({ status: 'closed' })}
        onUpsert={handleUpsert}
    />
)}
```

- **The page decides which modal is open**, with one union in its state, and passes the modal what it needs plus
  callbacks to report the result.
- **The modal holds its own state** (its form, its submission), in a `useState` with a `status` like a page.
- **It is rendered only while open**, so it mounts on each opening and its form starts from the values it receives: no
  state to reset by hand, no values left over from the previous opening.
- **Its frame is a component**: the backdrop, the box, the title and the close button are shared by every modal, in
  `components/Modal.tsx`.
- **The frame is a native `<dialog>`, opened with `showModal()` once mounted**: the browser keeps the focus inside,
  makes the page behind inert, announces a dialog to screen readers and styles the backdrop (`backdrop:`). Escape (its
  `cancel` event, prevented) and a click on the backdrop (a click whose target is the dialog itself) call `onClose`, so
  that the page's state alone decides when it closes. The page's scroll is still locked by hand. React's `autoFocus`
  can't reach a field of a dialog not yet open: the field to start with is marked `data-autofocus`, and the frame
  focuses it once open.
- **A panel that doesn't block the page** (a menu, a picker) is a native `popover` instead: Escape and a click outside
  close it by themselves, and CSS anchor positioning places it next to its button.

## Components and hooks

- **A component is extracted only when it is used in several places.** Splitting a page into components used once
  (`AlertsPanel`, `ShopMap`) moves its logic away without making it reusable. This applies to pieces of a screen, not
  to screens: a page or a modal always has its own file.
- **Hooks are for reusable technical logic** (`useGeolocation`, `useCountdown`), never for a screen's state: a
  `useShopAlerts` hook moves the state out of the page, which then no longer reads on its own.
- **Some repetition is accepted** (WET, _Write Everything Twice_): two pages displaying something the same way each
  write their own, as long as the two uses aren't clearly identical. Factor out on the third copy, or when two copies
  must change together. An abstraction made too early freezes a resemblance that is often only on the surface, then
  grows options to cover the cases that diverge, and ends up harder to read than the copies it replaced.

## Constants

```tsx
// At the top of the only file that uses it
const CATEGORY_COLORS: Record<TransactionCategory, string> = {
    need: 'bg-blue-100 text-blue-700',
    want: 'bg-red-100 text-red-700',
};

// In the render
<span className={`rounded-full px-2 ${CATEGORY_COLORS[transaction.kind.category]}`}>
```

- **Fixed data indexed by a type of the domain is a typed `Record`** (one entry per category, per locale), so that a
  new value without its entry fails the build.
- **A fixed value stays at the top of the only file that uses it**, in `SCREAMING_SNAKE_CASE` (`TIMEOUT`,
  `CATEGORY_COLORS`), and moves to `constants/` once a second file needs it. Two files styling the same value
  differently (a pill and a badge of the same color) each keep their own: a shared palette would gather the styles of
  several screens for a resemblance.
- **A small value that reads clearly where it is used** (a class name, a sign) stays inline.
- **Texts go in the translations** (see `translations.md`), unless they are the same in every language: a language's
  own name is written in that language, so that it can be found whatever the current one.
- **Class names are written whole**, in a constant as in the JSX: Tailwind only finds the classes written in full in
  the code, never one built from pieces (`bg-${color}-500`).
- **What depends on props, state or the translations is computed during render**, never held in a constant.

## Value objects

```ts
// value-objects/CalendarDate.ts
export type CalendarDate = Readonly<{ year: number; month: number; day: number }>;

type Month = Pick<CalendarDate, 'year' | 'month'>;

export const CalendarDate = {
    today: (): CalendarDate => { /* ... */ },
    parseMonth: (year: string | undefined, month: string | undefined): Month | null => { /* ... */ },
    isSelectableMonth: (date: Month) => { /* ... */ },
    nextMonth: (date: Month): Month => { /* ... */ },
    monthPath: (date: Month) => `/${date.year}/${String(date.month).padStart(2, '0')}`,
};

// In a page
const date = CalendarDate.parseMonth(params.year, params.month);
if (!date) return <ErrorPage code="ROUTE_NOT_FOUND" />;
const nextMonth = CalendarDate.nextMonth(date);
```

- **A value object is a value the frontend creates too**, not only receives from the API: a date read from the URL,
  today, the next month. An entity only ever comes from the API, through its mapper.
- **Its type and its functions share its name**: a `Readonly` type, and an object of pure functions next to it, as the
  mappers. The pages call them and never compute on its fields, so changing its representation (to `Temporal`, to a
  string) only changes its file.
- **A variant is a `Pick` of the type**, kept local, rather than a second exported type: a month is a `CalendarDate`
  without its day, and a full date can be passed where a month is expected.
- **Parsing a raw value returns the value or `null`**, when it can only fail one way. The domain's rules (a range, no
  date in the future) are separate functions, since a value out of range usually calls for a different reaction (a
  redirect rather than a "not found" page).
- **A standard type replaces it when one covers the concept**: dates use `Temporal` (`PlainDate`, `PlainYearMonth`),
  installed by `temporal-polyfill/global` in `main.tsx` until every browser has it. The example above is the value
  object Ledge had before: kept since it shows every rule, but Temporal now gives its operations
  (`month.add({ months: 1 })`, `a.equals(b)`), its rules (from 1970, not in the future) sit next to the entity they
  constrain, as functions under the entity's name (`Transaction.isSelectableMonth`), and the parsing of URLs in
  `routes.ts`.

## Where a function goes

Next to what it handles, never next to the functions that look like it: a `utils/date.ts` or a `helpers/format.ts`
grows into a drawer of everything. A function on a value object's fields goes in the value object, one that depends on
the locale goes in `useLocale()`, one on the HTTP transport in the services' helpers, and one that only serves a screen
stays in it. A function that fits nowhere is often the sign of a missing concept, the value object it belongs to.

The pages' URLs, read from their params and built for links (`parseMonth`, `monthPath`), go in `routes.ts` rather than
`App.tsx`: a `.tsx` file that exports anything but components loses fast refresh, and pages importing from `App.tsx`,
which imports them, would form a cycle. A URL starts with a fixed segment (`/year/2026`, `/month/2026-12`), so that a
dynamic one never competes with the other pages (`/profile`), and writes its values as the API does (`2026-12`). A page
is named after what the user comes to do (`/login`, `/forgot-password`, `/profile`), not after the API's resource
(`/sessions`, `/password-resets`, `/users/me`).

A value the page can do without goes in the query, and the page keeps its address without it: `/` shows the current
month and `/?month=2026-11` another one, `/statistics` the last 12 months and `/statistics?year=2026` a year. Its
navigation link stays highlighted whatever the value, and the default needs no URL of its own. A value without which the
page means nothing goes in the path (`/year/:year`, `/transactions/:id`).

A message for the next page only (the login page saying the password was changed) goes in the navigation's state:
`navigate('/login', { state: { passwordReset: true } })`, read with `useLocation().state`, typed `unknown`, so read
with care. It stays attached to that history entry (a reload keeps it) and leaves the URL alone, so it can't be shared
or bookmarked, unlike a query parameter.

A token never goes in a page's path or query, which the server receives and logs, but in its fragment
(`/register/complete#<token>`), which browsers never send. The page reads it from `location.hash` and sends it to the
API in the `Authorization: Bearer` header, passed in the call's `params.header`.

## No global state library by default

The only data shared between screens is the signed-in user, held in a context (see `session-and-errors.md`). Each page
loads its own data. A global store (Redux, Zustand) or a server-state library (TanStack Query) becomes worth it when
several screens share and must keep in sync a lot of server data, which is a decision to make when it happens, not
upfront.

## Naming

- **A file in a role folder ends with its role**: `LoginPage`, `UpsertTransactionModal`, `AuthGuard`, `AuthProvider`,
  `AuthContext`, `UserMapper`. One rule to remember, and a name that never clashes with what it relates to (`Login`
  next to the `login()` service, `User` the entity, `Auth` alone). It is the file's name too, in `PascalCase`.
- Pages are one per route, named after what they show (`YearPage` for `/year/:year`, `MonthPage` for `/month/:month`)
  rather than their place in the navigation (`HomePage`), and modals are named after what they do
  (`UpsertTransactionModal`, `DeleteTransactionModal`).
- What isn't a role is named after what it is or does: components (`Navbar`, `DateNavigator`), hooks
  (`useCountdown`), entities (`User`). A file holding a single type is named after it (`ErrorCode.ts`). Services are
  named after the resource (`auth.ts`, `transaction.ts`), their functions after the API route (`login`,
  `getUserTransactions`).
- A context file exports both the context and its hook (`AuthContext.ts` exports `AuthContext` and `useAuth()`), which
  throws when used outside its provider.
