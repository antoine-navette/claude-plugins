# Translations and formatting

Two different things, kept apart:

- **The texts the application writes** ("Total balance", "No expense for this month") depend only on the language.
  They live in one file per language, written by hand.
- **The data it displays** (amounts, dates, month names) follows the regional format: `en-GB` writes `05/12/2026` and
  `en-US` writes `12/5/2026`. `Intl` already knows these rules for every locale, so they are never written by hand.

## A single language

What follows is for an application offered in several languages. With only one, there is no translation file nor
`useLocale()`: texts are written where they are shown, error messages stay in their table, and data is formatted with
`Intl` for a fixed locale (`'fr-FR'`), where it is displayed.

## One file per language

```ts
// translations/en.ts: the reference language
export const en = {
    common: { loading: 'Loading...', cancel: 'Cancel' },
    month: {
        totalBalance: 'Total balance',
        toast: { date: (date: string) => `on ${date}` },
    },
    errors: { messages: errorMessages },
};

export type Translations = typeof en;

// translations/fr.ts
export const fr: Translations = {
    common: { loading: 'Chargement...', cancel: 'Annuler' },
    // ...
};
```

- **One language is the reference**, and its shape is the type of every other one: a missing text fails the build.
  Plain TypeScript objects, so there is no library, no key strings and no file to load.
- **Grouped by screen**, with what comes back everywhere in `common`. A text is named after its role in the screen
  (`submit`, `empty`), not after its wording.
- **A text with variables is a function** taking them, so each language places them where its grammar wants.
- **A group indexed by a type of the domain is a typed `Record`** (`Record<ErrorCode, string>`, one entry per
  category or currency), declared above the reference object: a new value without its text fails the build.
- **Whole sentences rather than words slotted into a shared one**: other languages agree words with each other ("un
  revenu", "une dépense"), so each variant gets its full sentence. When a sentence wraps markup (a name in bold), the
  text is split around it.
- **Each language writes its own typography and casing**: French puts a non-breaking space (` `) before `? ! : ;`.
  No CSS `capitalize` on translated texts, which would capitalize every word.
- **A library such as `react-i18next`** becomes worth it with plurals or many languages, not before.

## Reading them: `useLocale()`

```ts
const { t, formatAmount, formatPlainDate, formatMonth } = useLocale();
```

- **One hook gives the translations of the current language and the formatters**, built from the current locale with
  `Intl.NumberFormat` and `Intl.DateTimeFormat`. A day (`Temporal.PlainDate`) is formatted by its own
  `toLocaleString(locale)`, so that no time zone can shift it, and a month through its first day: a
  `PlainYearMonth` refuses to format in the locale's calendar ("Mismatched calendars").
- **The locale comes from the user's preferences when they are stored on the account**, and from the browser before
  signing in. A table maps each locale to its language (`en-GB` and `en-US` both to `en`).
- **A formatted value is passed to the text that contains it**: `t.month.toast.date(formatPlainDate(date))`. The
  text never formats anything.
- **`document.documentElement.lang` follows the locale**, for screen readers, hyphenation and the browser's own
  controls.
- **A decimal input accepts both a dot and a comma**, whatever the locale, without thousands separators: the only
  separator can then only be the decimal one.

## With a single language

Texts are written directly in the screens, and there is no `translations/` folder. The data still goes through the
hook's formatters, so adding a language later only moves the texts. Error messages stay one
`Record<ErrorCode, string>`, in `constants/`: the frontend has codes of its own (`NETWORK_ERROR`), and the wording
shown is the interface's choice, so the API sends codes, never messages.
