# Session and errors

## Loading the session

At startup, `AuthProvider` asks the API for the signed-in user (`me()`) and renders nothing else until it has the
answer:

- a user: they are signed in;
- no session: `me()` never returns, and the user is set to `null` through the lost session's callback (see below),
  which is not an error;
- any code (network, server, rate limit): an error page, with a retry button but no way back. These codes say
  nothing about the session, so they must not be mistaken for being signed out.

Only then is the rest of the application rendered. No page ever deals with a user "being loaded": `useAuth().user` is a
user or `null`, nothing else. The signed-in user is the only data shared between screens, and the context exposes it
with `setUser()`, which login, registration and logout call.

**When the API shows its sessions** (see the API conventions), the context holds the session instead, with its user:
`useAuth().session` is `(Session & { readonly user: User }) | null`, loaded from `GET /sessions/current` and set with
`setSession()`. Being signed in then means having a session, and the list of devices knows which one is this device
by its id. There is no `user` shortcut beside it, which would be the same data twice: pages read
`auth.session.user`. A route that only returns the user (`PUT /users/me/preferences`) replaces it in the session,
`setSession({ ...auth.session, user })`, and the session's own dates, never refreshed, are only read from the list.

## Guards

Routes are grouped under guards, which read `useAuth()`:

| Guard        | Lets through       | Otherwise                                             |
| ------------ | ------------------ | ----------------------------------------------------- |
| `AuthGuard`  | A signed-in user   | Redirect to `/login`                                  |
| `AdminGuard` | An administrator   | Error page `FORBIDDEN` (always nested in `AuthGuard`) |

They are display conveniences only: the API protects the data, on every request.

**A user is only moved when the page can't be shown.** Without a session, a private page has nothing to show, so
`AuthGuard` sends to the login page. A visitor's page (`/login`, `/register`, `/forgot-password`) can always be shown:
opened signed in, it says so ("You're already signed in as x"), with a link home and a button to log out, instead of
its form. There is no guard sending signed-in users away: they may have followed a link, or want another account, and
would land elsewhere without knowing why. A page opened from an email's link (`/reset-password`) works signed in or
not.

A redirect is then always the visible outcome of an action: once signed in, the login page calls `navigate('/')`
itself, rather than leaving it to a guard reacting to `setUser()`.

## Losing the session

A session can disappear while the application is open: signed out in another tab, deleted on the server. `request()`,
which every service goes through, checks every error: when its code is `UNAUTHORIZED`, it calls the callback
`AuthProvider` registered with `onUnauthorized()`, and never returns (see `api-access.md`). The user becomes `null`,
and `AuthGuard` redirects to the login page, wherever the user was. Pages never handle `UNAUTHORIZED`.

A page that knows its action deleted this device's session (a password reset of the signed-in account) sets the user to
`null` itself before moving on. Waiting for a `401` isn't enough: the login page it goes to makes no request, so it
would say the user, still believed signed in, is already signed in.

## Errors are codes

- **A page stores the code, never a message**: `{ status: 'error'; code: ErrorCode }`. A specific case is handled right
  after the service call, where the code is still precisely typed for that route.
- **`ErrorCode`** (`services/types/ErrorCode.ts`, next to the services that return it) is every error code of the API,
  extracted from the generated schemas, plus the front-only ones: `NETWORK_ERROR`, and `ROUTE_NOT_FOUND` for the
  router's own 404 page.
- **The message shown comes from `t.errors.messages[code]`**, a `Record<ErrorCode, string>` in each language's
  translations (see `translations.md`): a new API code that has no message fails the build.
- **An error preventing the whole page from showing renders `<ErrorPage code={code} />`.** It offers a retry button,
  which reloads the application, for transient errors only (`NETWORK_ERROR`, `INTERNAL_SERVER_ERROR`,
  `TOO_MANY_REQUESTS`): the others would just happen again.

## Validating and cleaning the input

The API accepts only clean input and checks its business rules itself, answering a generic `422` when one is broken. So
the frontend owns the input experience:

- **It checks the same rules before sending** (required fields, lengths, formats), to show a precise message next to
  the right field. A `422` from the API then reveals a frontend bug, not a user mistake.
- **It cleans the input as it is typed or before sending**: an email lowercased, the spaces around a name trimmed. The
  API refuses such values instead of fixing them silently.
- A rule changed on the API must be changed here too, or users meet `422`s they can't understand. Writing it twice is
  accepted: sharing it would take a package common to both apps, for a handful of rules.

## Validating a form

```tsx
const [form, setForm] = useState({ name: '', amount: '' });
// The errors are only shown once a submit was tried, then follow the typing
const [isSubmitted, setIsSubmitted] = useState(false);

// Derived on each render, on what would be sent, in the order of the fields: each key is its field's id
const name = form.name.trim();
const amount = form.amount === '' ? null : Math.round(Number(form.amount.replace(',', '.')) * 100);
const errors = {
    name: Transaction.validateName(name),
    amount: Transaction.validateAmount(amount),
};
const shownErrors = isSubmitted ? errors : { name: null, amount: null };

const handleSubmit = async (e: FormEvent) => {
    e.preventDefault();

    setIsSubmitted(true);
    const invalidField = Object.entries(errors).find(([, code]) => code)?.[0];
    if (invalidField) {
        document.getElementById(invalidField)?.focus();
        return;
    }
    // ...
};

// In the render
<form onSubmit={handleSubmit} noValidate>
    <input
        id="name"
        aria-invalid={shownErrors.name !== null}
        aria-describedby={shownErrors.name ? 'name-error' : undefined}
    />
    <FieldError id="name-error" message={shownErrors.name && t.validation[shownErrors.name]} />
```

- **The browser doesn't validate** (`noValidate` on every form): its messages are generic, in the browser's language
  rather than the app's, can't be styled, and its rules differ from the API's (`type="email"` takes `a@b`). The
  attributes that only shape the typing stay: `type`, `inputMode`, `autoComplete`, and `maxLength` or an input filter
  that ignores a keystroke beyond a limit, which then needs no message.
- **A rule lives where the API keeps it**: under its entity (`Transaction.validateName`, `User.validatePassword`), in
  a value object when several screens share the value (`Email.validate`, as the API's `Email`), in the form when it
  only concerns it (a day picked from a list, required). It returns a code or `null`, like the API's, whose message is
  in the translations' `validation` table.
- **The errors are derived during render**, never stored: only whether a submit was tried is. Nothing is refused
  before the user is done: the messages appear on the first submit, then follow the typing and disappear once the
  field is fixed. A refused submit sends nothing and focuses the first invalid field.
- **A refused field shows it**: a red border, `aria-invalid`, and its message under it (`FieldError`), linked by
  `aria-describedby` so that screen readers read it with the field.
- **A submit button is disabled only when there is nothing to send**: a request in progress, or an edit form without
  change. Never because the form is invalid: a disabled button doesn't say what is missing, the submit does.
- **A password being chosen lists its rules under the field** (`PasswordRules`), ticked off as it is typed: green once
  met, gray before a submit, red after. Its validation returns a single code, the list saying which rules are missing.
  An existing password (login, current password) is only required: its rules are never hinted at, an older one may
  not follow them.
