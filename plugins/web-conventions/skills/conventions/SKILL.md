---
name: conventions
description: Conventions for React frontends (Vite) talking to a typed API through generated OpenAPI types (folder structure, pages and their state, services, entities and mappers, session, guards, error handling, translations and formatting). Use when writing, reviewing or refactoring the frontend code of a project that follows them, or when aligning a project on them.
---

# Web conventions

These are default conventions, written as decisions with their reasons so they can be adapted to another stack (the
examples use React, Vite, react-router and openapi-fetch).

## The project comes first

Read the project's `CLAUDE.md` and documentation before applying anything here. When the project states a different
choice, follow the project. When a convention here contradicts what the project does or says, or when it is unclear
which applies, point it out and ask before changing anything.

## How to work

- **Aligning an existing project**: first list the gaps between the project and these conventions, then propose the
  changes as separate steps, smallest and safest first. Implement one step at a time and let it be reviewed before the
  next.
- **Discuss before implementing** any choice that isn't obvious, with the trade-offs, instead of picking silently.
- **Stay within the requested scope**: mention a related improvement instead of doing it.
- **Check statically** (type checking, linting, formatting) before handing work back.
- **Never commit or push** unless asked.

## Key rules

- The code favours reading over anticipating: a page holds its own state and reads top to bottom, a component is
  extracted only when reused, hooks are for reusable technical logic, and some repetition is accepted. Pages and
  modals are screens: each has its own file, in `pages/` or `modals/`.
- Data flows page → service → HTTP client → mapper. Pages never see `fetch`, the client nor the generated types.
- Services are plain functions, one per API route and named like it, returning `[value, null] | [null, 'CODE']` (or
  `'CODE' | null`), with `NETWORK_ERROR` when the request doesn't complete. They all go through one `request()`
  helper.
- Fixed data indexed by a domain type is a typed `Record`. A fixed value stays at the top of the only file using it,
  and moves to `constants/` once a second one does.
- Entities are `Readonly` types, not classes, with `Date`s for the instants and `Temporal.PlainDate`s for the days the
  API sends as strings, whatever the API calls them (one of its read models is an entity here). Mappers convert the
  API's schemas into them. Values the frontend creates too are value objects, a type and its pure functions under one
  name, unless a standard type already covers them: dates use `Temporal` directly.
- A function goes next to what it handles (a value object, `useLocale()`, the services' helpers, its screen), never in
  a `utils/` drawer.
- The session is loaded before anything renders, so `useAuth().user` is a user or `null` (or `useAuth().session`, with
  its user, when the API shows its sessions). Any `UNAUTHORIZED` response signs the user out, and is never returned to
  a page.
- Errors are stored as codes and shown through one message table. The frontend validates and cleans the input before
  sending, since the API refuses anything else: in JS rather than by the browser (`noValidate`), with the API's rules
  under their entity or value object, and the messages shown once a submit was tried.
- Texts live in one typed file per language, the reference one giving the type of the others. Data (amounts, dates) is
  formatted with `Intl` for the current locale, never written by hand. Both come from `useLocale()`. With a single
  language, texts are written in place and data formatted for a fixed locale.

## References

Read the file matching the task:

| File                               | Read it to                                                                           |
| ---------------------------------- | ------------------------------------------------------------------------------------ |
| `references/structure.md`          | place a file or a constant, write a page or a modal, extract a component, name things |
| `references/api-access.md`         | call the API: generated types, HTTP client, services, entities, mappers              |
| `references/session-and-errors.md` | handle the session, guards, error codes and messages, input validation               |
| `references/translations.md`       | write or translate a text, format an amount or a date, handle the locale             |
