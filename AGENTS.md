# AGENTS.md

## Cursor Cloud specific instructions

This repo is a single **Next.js 14 (App Router) static frontend** app — a Korean
academic-calendar page for 국민대학교 일반대학원 (`src/app/page.tsx`). There is **no
backend, database, or external service**; everything runs client-side.

### Services / commands
Standard scripts are in `package.json`:
- Run dev server: `npm run dev` → serves on http://localhost:3000
- Build: `npm run build` (also type-checks; succeeds cleanly)
- Prod start: `npm start`

### Non-obvious caveats
- **The homepage is client-rendered.** `src/app/page.tsx` uses `"use client"` and
  returns `null` until `mounted` is true, so `curl http://localhost:3000` returns
  a 200 with an essentially empty body. To verify content (header, month buttons,
  schedule table) you must load it in a real browser, not via curl.
- **`npm run lint` hangs on an interactive prompt.** The repo ships an
  `eslint.config.mjs` (ESLint flat config, Next 15 style) plus `next.config.ts`
  and `postcss.config.mjs` that reference packages not in `package.json`
  (`@eslint/eslintrc`, `@tailwindcss/postcss`). Next 14's `next lint` does not
  read the flat config, finds no `.eslintrc`, and prompts "How would you like to
  configure ESLint?" — blocking non-interactively. Type/lint validation still
  runs successfully as part of `npm run build`, so use `npm run build` for
  validation instead of `npm run lint` (unless the lint config is migrated).
