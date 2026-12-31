# Contributing

Thanks for helping with Attendance Maxxing. Keep changes focused; prefer a small PR that does one job well.

## Setup

Follow the [README](README.md) local setup. You need Node.js 22.13+ and npm.

```bash
npm ci
npm run dev
```

Optional: copy `.env.example` to `.env.local` if you are testing Gemini/Groq vision or Supabase login. The planner and most tests work with empty keys.

## Branch and pull request workflow

1. Branch from the latest `main` with a short, descriptive name.
2. Keep the diff scoped to the issue or feature. Do not mix unrelated refactors.
3. Run `npm test` (and `npm run lint` for UI or config changes) before you push.
4. Open a pull request against `main`. Describe what changed, how you verified it, and any follow-ups.
5. For timetable parsing bugs, attach an anonymized sample plus expected day, time, subject and group. For planner changes, include a small schedule and the expected totals.

Upstream feature discussion lives on the original project’s issues when relevant (for example shared date-specific timetable changes and half days).

## Tests

```bash
npm test
```

This runs Node’s built-in test runner on `tests/*.test.mjs`:

| File | Focus |
| --- | --- |
| `engine.test.mjs` | Planner budgets, pins, holidays, credited events, modes |
| `extraction.test.mjs` | Reader, vision mocks, `/api/extract` and `/api/plan` validation |
| `slots.test.mjs` | Batch / minor / lab alternatives and slot choices |
| `cloud.test.mjs` | Account snapshot allowlist and optimistic save checks |

Vision tests mock providers and need no API keys. Add or extend a test when you change planning rules or extraction behavior.

## Code style

- Match the surrounding file: much of the planner and reader is plain ESM (`.mjs` / `.jsx`); newer UI pieces may use TypeScript.
- Run `npm run lint` (ESLint with `eslint-config-next` core-web-vitals and TypeScript rules). Vendored `components/ui/**` keeps looser unused-var and hooks rules on purpose.
- Prefer clear validation errors and small pure helpers in `lib/` over large UI-side special cases.
- Do not commit `.env.local`, secrets, real student timetables, or service-role keys.
- Leave generated folders alone (`.next/`, `node_modules/`). Do not treat empty Drizzle placeholders as a second database path unless you are intentionally wiring one.

## What not to invent

Document and implement only behavior that exists. If a college rule is unclear, ask or open an issue rather than guessing attendance policy.
