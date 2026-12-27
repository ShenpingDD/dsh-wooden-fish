# Changelog

All notable changes to this project are documented here.

## [2.1.0] — 2026-12-27

DeepSeek Harness **0.4.0-rc.1** compatibility.

### Changed

- `engines.dsh` relaxed from `>=0.2.2-rc.1 <0.3.0-0` to `>=0.2.2-rc.1 <0.5.0-0`, so DSH 0.4.0-rc.1 accepts the plugin while 0.2.x stays supported.
- Re-audited both halves against the 0.4.0-rc.1 sources shipped inside the desktop app's `app.asar`; no source changes were needed:
  - **Host** (`lib/index.js`): `inject: ['webServer']`, the three `kind: 'exact'` routes (`/muyu/knock`, `/muyu/summary`, `/muyu/client-hello`) registered through `webServer.register` (still returns a disposer), and `ctx.effect(() => disposer)` keep the same contract. The routes omit `auth`, so they default to `required` as before; the same-origin browser client is admitted by DSH's connection authentication, like any `/api` fetch.
  - **Client** (`lib/client.js`): `shell.overlay` and `settings.section` are still `kind: 'list', scope: 'root'`; `slots.register({ name, id, order, label })` still accepts a plain-string `label` (`SlotLabel = string | (() => string)`); `window.__ModuleLoader__.load({ id, factory })` and the `dsh.client.inject: ['@deepseek-ai/dsh-client-ui-renderer']` dependency are unchanged.
- README / README.zh compatibility notes updated: DSH range is now `<0.5.0-0`, with 0.4.0-rc.1 checked against its shipped sources and 0.2.2-rc.5 remaining the end-to-end verified release.

## [2.0.2] — 2026-12-26

First npm release.

### Changed

- Published on npm as **`@shenpingdd/dsh-wooden-fish`** — the unscoped `dsh-wooden-fish` name on npm belongs to an unrelated package, so the npm package is scoped. Install with `dsh plugin --profile web add @shenpingdd/dsh-wooden-fish`.
- The client module id, host plugin name and the `cordis.patch.yml` row's `name` follow the scoped package name (the entry `id` stays `dsh-wooden-fish`); README quick start now lists the npm install first.

## [2.0.1] — 2026-11-25

Marketplace assets, plus a contrast fix the storefront screenshots surfaced.

### Added

- `assets/icon-512.png` / `assets/icon-180.png` — storefront tile drawn from the in-app mascot (wood fish on its stand, knock ripples), reads at 96 px.
- `assets/screenshots/*.png` + `screenshots.json` — three real captures from DeepSeek Harness 0.2.2-rc.5: floating pet with the today tooltip, settings heatmap, and the knock feedback (`+1`, mallet swing, ripple). Storefronts read this file instead of guessing from the README.
- README / README.zh: screenshot section.

### Fixed

- Settings page accent colors were invisible on dark themes: the selected range tab drew `--dsw-alias-brand-primary` (white in dark themes) as a background **and** `#fff` as text, and the stat numbers, today-cell outline and show/hide switch used the same token. All four now use the plugin's own wood amber via `--dsh-muyu-accent`, matching the design spec in both themes.

## [2.0.0] — 2026-11-24

Renamed to **`dsh-wooden-fish`** (was `wooden-fish-dsh`) so both of my DSH plugins share one naming scheme (`dsh-4quadrant-todo`), and re-verified against DeepSeek Harness 0.2.2-rc.5.

### Changed
- **Package and repository renamed** `wooden-fish-dsh` → `dsh-wooden-fish`; the plugin entry id, client module id and the `cordis.patch.yml` row follow the new name. GitHub keeps redirecting the old URLs, but the install spec is now `github:ShenpingDD/dsh-wooden-fish`.
- `package.json` now declares `repository` / `homepage` / `bugs`, `engines` (`node >=20`, `dsh >=0.2.2-rc.1 <0.3.0-0`) and the `dsh-plugin` / `dsh` keywords, so the plugin-market registry and npm probes can resolve the repo.

### Unchanged on purpose
- Data file stays `$DSH_HOME/wooden-fish-data.json` and routes stay `/muyu/*`, so existing counts and any local integration keep working across the rename (nothing to migrate).

## [1.1.0] — 2026-09-19

DeepSeek Harness **0.1.5** compatibility + trend-chart redesign.

### Fixed
- **The client half stopped mounting on DSH 0.1.5.** `dsh.client.inject` declared `@deepseek-ai/dsh-client-runtime` (removed in 0.1.5) and `@deepseek-ai/dsh-client-ui-slots`; an unsatisfiable inject left the client entry waiting forever, so `apply()` never ran and the fish silently disappeared (the host half kept working, so nothing was logged). The package now injects `@deepseek-ai/dsh-client-ui-renderer`, which provides the `slots` service in 0.1.5.

### Added
- **Calendar heatmap** (GitHub-contribution style) replaces the bar chart: 3 / **6 (default)** / 12-month ranges, 5-level wood ramp, month + weekday labels, hover tooltip, today outline, and a per-range summary line
- **Scrollbar-free responsive heatmap**: cells share the panel width equally (larger for short ranges, compact for the 1-year view) and the wrapper clips horizontally, so no horizontal scrollbar appears at any width; the last 8 columns right-anchor their tooltips
- **Position + visibility persistence** (localStorage): the fish returns to where you left it and stays hidden across reloads
- **Theme adaptation**: chrome (cards, borders, text, buttons, tooltip) follows the active DSH theme through the official `--dsw-alias-*` CSS variables — including the sakura theme
- `POST /muyu/client-hello` self-proof route: the client half reports on mount, recorded in `$DSH_HOME/muyu-host-diag.json` (a server-side answer to "is the UI actually mounted?")
- `knock` / `summary` responses now carry the full `days` map (the heatmap's data source)

### Changed
- Settings-header fish 72 px → 64 px

## [1.0.0] — 2026-08-19

Initial open-source release.

### Added
- Floating draggable wooden fish in the `shell.overlay` slot
- Knock feedback: fish shake + mallet swing + ripple ring + floating "+1"
- Hover bubble showing today's count ("今天已敲 N 次"), refreshed on hover
- Per-day counting persisted to `$DSH_HOME/wooden-fish-data.json` (plain JSON, `node:fs` writes with 600 ms debounce)
- Host JSON routes on the harness `webServer`: `POST /muyu/knock`, `GET /muyu/summary`
- Settings section 「电子木鱼」: today / total / streak cards + 7/14/30-day bar chart
- Show/hide toggle with a "restore" pill while hidden
- Zen wood style, light/dark theme aware, zero network calls

### Engineering notes
- Host must declare `inject: ['webServer']` — an empty `inject` applies before services are ready and `ctx.get()` returns `undefined` for every service
- Client is a web `ModuleLoader` bundle; persistence intentionally does not depend on the `fs` ctx service
- Smoke test: `node scripts/smoke.mjs` (mock host apply + route registration + counting + debounced persistence + dispose)
