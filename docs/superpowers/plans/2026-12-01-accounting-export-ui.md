# Accounting Export UI Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Dolibarr-like export page in the module: pick a period, download the CSV or the PDF bundle.

**Architecture:** Module-owned Vue page mounted by the host via `registerPage` (`frontend/index.d.ts`). Host supplies Vue, router, Axios (`extensions.client`), i18n. Module ships compiled `dist/init.js` + `dist/style.css`, committed and signed per release.

**Tech Stack:** Vue 3 + TypeScript (module-owned), Vite build, Tailwind classes compiled into the module's own stylesheet.

**Spec:** Companion to `2026-11-30-accounting-export.md` (API). Page mounts at `/admin/modules/accounting-export/export`. Two month inputs (`from`/`to`, default = last full month), Download CSV + Download bundle buttons, row-count line. English + French strings (accountant reads French).

## Global Constraints

- API calls only through `extensions.client` — never bare `fetch`, never own axios instance (thin clients).
- No root-relative `/api` URLs in templates or code; pass paths to `extensions.client`.
- Self-contained CSS: host Tailwind scan never sees module markup — everything the page needs comes from the module's compiled stylesheet (host reset + theme vars OK, host utility classes forbidden).
- No remote http(s) scripts or styles — local module paths only (mobile clients skip remote ones).
- `dist/` committed, reproducible: release ships the exact compiled assets; AGPL source for every shipped byte stays in the repo.
- Page meta carries the same ability the API requires; unbeholden roles see nothing.

## Review Focus

- Period spanning zero documents downloads a header-only CSV, not an error — test with an empty month.
- `from` later than `to` is rejected client-side before any request — test the swapped-dates case.
- Company switch mid-page resets state and re-targets the new company — test via `company:changed` listener.
- French locale shows French labels, English fallback intact — test both locales render.
- Bundle download on a large month streams without freezing the page — test with the biggest seeded month.

---

### Task 1: Frontend toolchain + mounted hello page

**Files:**
- Create: `package.json`, `vite.config.ts`, `tsconfig.json`, `src/init.ts`, `src/pages/ExportPage.vue`
- Create: `lang/en/export.php` (or JSON per module convention), `lang/fr/export.php`
- Test: build output exists; page mounts in a dev host

**Interfaces:**
- Consumes: `InvoiceShelfExtensionApi.registerPage`, host router/i18n (no direct imports of host code)
- Produces: `PageContribution { module: 'accounting-export', id: 'export', path: 'export', component: ExportPage }` rendering a heading; `dist/init.js` + `dist/style.css` committed

- [ ] **Step 1: Restore the build files**

`package.json` (vue, vite, typescript — no second framework runtime), `vite.config.ts` (library mode → `dist/init.js`, CSS → `dist/style.css`), `pint.json` exclude for `dist/`.

- [ ] **Step 2: Write `src/init.ts` registering the page**

```ts
export default function (extensions: InvoiceShelfExtensionApi) {
  extensions.registerPage({ module: 'accounting-export', id: 'export', path: 'export', component: ExportPage });
}
```

- [ ] **Step 3: Build and verify assets land in `dist/`**

Run: `npm run build && ls dist/init.js dist/style.css`
Expected: both files exist, no host-absolute URLs inside

- [ ] **Step 4: Mount check in a dev host with the module installed**

Open `/admin/modules/accounting-export/export`, expect the heading; switch company, expect no console errors.

- [ ] **Step 5: Commit**

```bash
git add package.json vite.config.ts tsconfig.json src lang dist
git commit -m "feat(ui): export page scaffold mounted at accounting-export/export"
```

### Task 2: Period filter + CSV/bundle download

**Files:**
- Modify: `src/pages/ExportPage.vue`
- Modify: `lang/en/export.php`, `lang/fr/export.php`
- Test: manual in browser against seeded data

**Interfaces:**
- Consumes: `GET accounting-export/transactions?from&to` (CSV), `GET accounting-export/bundle?from&to` (zip) via `extensions.client` with `responseType: 'blob'`
- Produces: month inputs defaulting to last full month, download buttons, `X documents` count line, success/error via `extensions.notify`

- [ ] **Step 1: Build the filter + download flow**

Two `<input type="month">`, swapped-dates guard (notify error, no request), CSV button saves `transactions-YYYY-MM.csv`, bundle button saves `accounting-export-YYYY-MM.zip`. Filenames from the chosen period, never from server paths.

- [ ] **Step 2: Verify against seeded data**

Run: pick a seeded month, download CSV, compare with API output byte-for-byte.
Expected: identical; empty month yields header-only CSV with success notice

- [ ] **Step 3: Verify French strings**

Run: switch host locale to French, reload page.
Expected: French labels, no missing-key warnings

- [ ] **Step 4: Commit**

```bash
git add src lang
git commit -m "feat(ui): period filter with CSV and bundle download"
```

### Task 3: Company switch + ability gate + release hygiene

**Files:**
- Modify: `src/init.ts`, `src/pages/ExportPage.vue`
- Test: manual role + company checks

**Interfaces:**
- Consumes: `extensions.on('company:changed')`, `PageRouteMeta.ability`, module `validate-package` CLI
- Produces: stale state cleared on company change; page hidden without the ability; `validate-package` green

- [ ] **Step 1: Handle company change and gating**

Subscribe `company:changed`, reset period/results to defaults for the new company. Set `meta.ability` to the API's required ability id.

- [ ] **Step 2: Verify as a restricted role and after company switch**

Run: log in as a role without the ability → page 403s/hides; switch company → inputs reset, no previous company's data flashes.
Expected: no leak, no error

- [ ] **Step 3: Run package validation**

Run: module `validate-package` (manifest, providers, declared assets, dependency policy).
Expected: green

- [ ] **Step 4: Commit**

```bash
git add src
git commit -m "feat(ui): company-switch reset and ability gating"
```
