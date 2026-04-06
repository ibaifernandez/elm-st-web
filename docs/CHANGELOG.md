# Changelog

All notable changes to this project are documented in this file.

## [Unreleased]

### Notes
- No release-blocking work pending after the 6 April 2026 project closure; future changes are maintenance/evolution.

## [2026-04-06]

### Changed
- Project closure state documented:
  - `docs/BACKLOG.md` now marks `SEO-009` as `DONE` and records the closure as `verde tecnico / ambar externo aceptado`.
  - `docs/ROADMAP.md` now reflects the project as closed for migration/hardening/portfolio scope.
  - `docs/INDEXATION-RUNBOOK.md` now records the 6 April 2026 Search Console/Bing status snapshot.

### Notes
- Google Search Console accepts the sitemap as correct and reports 11 discovered URLs, still pending indexation as `Descubierta: actualmente sin indexar`.
- Bing Webmaster Tools accepts the sitemap, reports 11 discovered URLs, and confirms the home URL as indexed successfully with no SEO/GEO issues.
- No technical blocker was found in production (`robots`, sitemap, canonical, `hreflang`, availability), so the remaining Google delay is treated as external indexation latency.

## [2026-03-27]

### Fixed
- Dossier heading hierarchy for Bing SEO validation:
  - `dossier-tecnico.html` and `en/technical-dossier.html` now use a page-level `h1` in the hero instead of `h2`.
  - `css/style.css` now styles the dossier hero title through `.dossier-hero h1` to preserve the published look and feel.

### Changed
- Dossier freshness signals aligned with the heading fix:
  - Both dossier pages now show March 27, 2026 as the latest technical update date.
  - `sitemap.xml` now refreshes `lastmod` for dossier routes after the semantic SEO update.
- E2E coverage now asserts a single `h1` on dossier ES/EN routes to prevent heading-regression drift.
- GitHub Actions runtime deprecation hardening:
  - `.github/workflows/quality-gate.yml` now uses `actions/checkout@v5`, `actions/setup-node@v5`, and `actions/upload-artifact@v6` to align the workflow with Node 24-ready action releases.
- Indexation follow-up notes refreshed:
  - `docs/INDEXATION-RUNBOOK.md` now records the 27 March 2026 Search Console/Bing status snapshot and sets the next review window between 3 April 2026 and 7 April 2026.

## [2026-03-23]

### Added
- Indexation operations runbook:
  - `docs/INDEXATION-RUNBOOK.md` now documents Google Search Console / Bing Webmaster Tools governance, sitemap submission state, review triggers, and critical URL inspection checklist.

### Changed
- Public technical dossier ES/EN now reflects external indexation governance:
  - `dossier-tecnico.html` and `en/technical-dossier.html` now state that Google Search Console and Bing Webmaster Tools are active operational tools.
  - Both dossier pages now mention the production sitemap submission date (`2026-03-23`) and link the new indexation runbook in source docs.
  - Dossier technical update stamp refreshed to March 23, 2026.
- SEO/project docs synchronized with the new operating state:
  - `README.md` now references the indexation runbook and notes external indexation tooling as active.
  - `docs/BACKLOG.md` and `docs/ROADMAP.md` now track initial indexation governance and the pending post-processing review task.
  - `llms.txt` now includes the new indexation runbook in key docs.
- `sitemap.xml` now refreshes `lastmod` for the dossier routes after the indexation-governance update.
- External link CI stability hardened for anti-bot social profiles:
  - `scripts/external-link-ignore.json` now allows the `ibaifernandezec` Facebook/Instagram profile URLs that can return transient `429` responses in CI.

## [2026-03-12]

### Fixed
- Netlify 404 parity and localization:
  - `404.html` now uses the current shared header shell (including dossier CTA and language switch source link).
  - All local assets/scripts in `404.html` now use root-absolute paths so nested missing routes like `/en/vwre` no longer lose CSS/JS/images.
  - The single Netlify `404.html` now localizes navigation, copy, and footer to English automatically for `/en/*` missing routes.
  - E2E coverage now validates both Spanish and English 404 behavior on real missing routes.

### Changed
- Documentation and QA consolidation:
  - Operational Markdown docs moved from repository root to `docs/`.
  - QA CSVs moved from `qa/` to `docs/qa/`.
  - Versioned technical reports moved from `reports/` to `docs/reports/`.
  - `README.md`, `AGENTS.md`, `llms.txt`, dossier source links, release tooling, and tests updated to the new structure.
  - Fresh technical snapshot generated at `docs/reports/releases/2026-03-12.md`.
- Observability runtime hardening:
  - `netlify/functions/runtime-config.js` now normalizes `SENTRY_ENVIRONMENT` to lowercase before exposing runtime config.
  - `js/main.js` now normalizes `sentryEnvironment` before `Sentry.init(...)` to guarantee stable `production` filtering in Sentry rules.
- Alerting runbook aligned with production policy:
  - `ALERTING.md` now documents active thresholds (`P1: 10 events/15m`, `P2: 3 events/60m`) and re-notify windows.
- Branch governance documentation synchronized with production state:
  - `README.md`, `BACKLOG.md`, and `ROADMAP.md` updated to reflect `main` as protected production branch and PR-first workflow.
  - `.github/workflows/quality-gate.yml` push trigger simplified to `main` (legacy `codex` trigger removed after branch rotation).
- Final low-risk repo hygiene:
  - `README.md` and `_headers` no longer advertise removed `vendor/` / `videos/` legacy paths.
  - Repository structure now reflects only active runtime asset buckets.

### Removed
- Legacy deployment and repository residue no longer used in Netlify production:
  - `.cpanel.yml`
  - `inicio.html`
  - `error-404.html`
  - `en-construccion.html`
  - `pages/`
  - `js/main-original.js`
  - tracked `Thumbs.db` artifacts
- Additional dead asset residue confirmed unreferenced in runtime:
  - `vendor/jquery.js`
  - `vendor/zepto.js`
  - `videos/Elm-St-Reel.mp4`
  - non-minified `dist/lity.css` / `dist/lity.js`
  - `rs-plugin/css/settings-ie8.css`
  - `rs-plugin/js/jquery.themepunch.enablelog.js`
  - `rs-plugin/js/jquery.themepunch.revolution.js`
  - `rs-plugin/assets/arrows.psd`
  - `rs-plugin/assets/small_arrows.psd`

## [2026-03-11]

### Added
- Interactive source-doc reader in dossier pages:
  - New modal runtime script: `js/dossier-modal.js`.
  - Source links in ES/EN dossier now open local Markdown docs in-page (`README.md`, `ARCHITECTURE.md`, `ROADMAP.md`, `BACKLOG.md`, `CHANGELOG.md`).
- E2E coverage for dossier source-doc modal behavior:
  - `tests/e2e.spec.js` validates modal open, content load, and close (ES/EN).

### Changed
- Dossier information architecture:
  - "Objetivo del dossier" moved to the beginning of dossier content in ES/EN.
  - Card layout hardened into deterministic two-column grid to prevent dropped/misaligned blocks.
- Responsive behavior for dossier and modal:
  - `css/responsive.css` now enforces stable one-column fallback on tablet/mobile and modal sizing on small screens.
- JS lint scope expanded:
  - `package.json` (`lint:js`) now includes `js/dossier-modal.js`.
- CI scheduling resilience:
  - `.github/workflows/quality-gate.yml` now resolves scheduled checkout from repository default branch (ready for `main`/`legacy` branch reordering).

### Fixed
- Inconsistent dossier card flow where one block could visually "fall" below its intended row.
- Missing interactive behavior for dossier source documentation links.
- Bootstrap float interference in dossier cards:
  - Dossier cards now render through native `.dossier-grid` + `.dossier-grid-item` wrappers (no `col-md-6` dependency inside dossier cards).
  - Added E2E structural assertions for deterministic card sequence and objective-first ordering.

## [2026-03-10]

### Added
- Floating language switcher UX (portfolio-like "pelotita") generated from existing ES/EN route pairs:
  - implemented in `js/main.js` + styles in `css/style.css` and `css/responsive.css`.
- Optional invisible captcha hardening for contact forms:
  - `netlify/functions/runtime-config.js` (runtime site key exposure from env).
  - `netlify/functions/verify-turnstile.js` (server-side Turnstile verification).
- QA matrix extensions for manual review of new language switcher and captcha hardening:
  - `qa/qa-desktop.csv`
  - `qa/qa-mobile.csv`
- Runtime observability wiring for frontend errors:
  - `netlify/functions/runtime-config.js` now exposes sanitized `sentryDsn`, `sentryEnvironment`, and `sentryRelease`.
  - `js/main.js` initializes Sentry browser SDK conditionally from runtime config.
- New serverless contact submit endpoint:
  - `netlify/functions/submit-contact.js` validates fields + Turnstile server-side.
  - Stores submissions in function logs as durable fallback backend (sin dependencia de Netlify Forms).
  - Optional Resend delivery (`RESEND_API_KEY`, `CONTACT_TO_EMAIL`, `CONTACT_FROM_EMAIL`).
- Route-level performance budgets and release reporting automation:
  - `performance-budgets.json`
  - `scripts/check-performance-budgets.mjs`
  - `scripts/generate-release-report.mjs`
- First technical release report snapshot:
  - `reports/releases/2026-03-10.md`
- Public technical dossier pages (portfolio/vibe-coder track):
  - `dossier-tecnico.html`
  - `en/technical-dossier.html`
- Alerting runbook:
  - `ALERTING.md` (P1/P2/P3 policy + incident flow).

### Changed
- Main navigation now includes a visible "Dossier" CTA item in ES/EN routes with contrasted button styling.
- Dossier navigation CTA refined to two-line labels (`Dossier`/`Técnico`, `Technical`/`Dossier`) with stabilized alignment.
- Public dossier pages (`dossier-tecnico.html`, `en/technical-dossier.html`) redesigned with hero, KPI strip, card layout, and clearer technical hierarchy while preserving site visual language.
- CSP updated to allow optional Turnstile runtime endpoints:
  - `_headers` now includes `https://challenges.cloudflare.com` in `script-src`, `connect-src`, and `frame-src`.
- CSP updated for Sentry browser SDK + ingest endpoints:
  - `_headers` now includes `https://js.sentry-cdn.com` in `script-src`.
  - `_headers` now includes Sentry ingest domains in `connect-src`.
- Local test server now stubs Netlify function endpoints used by form hardening:
  - `scripts/serve-test.mjs`.
- Netlify config validator now checks required function files:
  - `scripts/check-netlify-config.mjs`.
- Contact submit frontend flow:
  - `js/main.js` no longer posts to `/`; it now sends to `/.netlify/functions/submit-contact`.
  - Turnstile verification is enforced on the server in final submit path.
- E2E language-switch checks now validate the floating switcher contract instead of header text chip:
  - `tests/e2e.spec.js`.
- Backlog and roadmap synchronized with migration state, SEO/i18n completion, and captcha rollout status:
  - `BACKLOG.md`
  - `ROADMAP.md`
- Quality workflow hardened:
  - weekly schedule enabled (`cron: 0 13 * * 1`).
  - checkout forced to `codex` for scheduled runs.
  - CI artifact for `latest-ci.md` technical release snapshot.
- Lighthouse CI stability hardening:
  - `.lighthouserc.json` now collects `3` runs per route (median-based assertions).
- Google Analytics runtime load delayed further to reduce Lighthouse TBT noise in CI:
  - delay moved from `2500ms` to `8000ms` in public ES/EN pages.
- QA coverage expanded to dossier pages:
  - `tests/e2e.spec.js`, `tests/a11y.spec.js`, `_redirects`, sitemap/URL lists.

## [2026-03-09]

### Added
- Linux visual baseline snapshots for CI stability:
  - `tests/visual.spec.js-snapshots/*-chromium-linux.png`
- WebP optimized assets for critical home visuals:
  - `images/slides/slide-1.webp`
  - `images/slides/slide-2.webp`
  - `images/bg/testi-bg.webp`

### Changed
- Home routes now prefer optimized WebP with safe fallback:
  - `index.html`, `inicio.html`, `en/index.html` use `srcset` for hero slides.
  - `css/style.css` uses `image-set(...)` for testimonial/parallax background.
- Quality workflow trigger updated for branch strategy:
  - push now includes `codex` and `codex/**`.
- Visual regression stability in CI:
  - targeted `maxDiffPixelRatio` tolerance added for known Linux drift cases in `tests/visual.spec.js`.
- Language UX:
  - visible ES/EN switch added in main navigation across public ES and EN pages.
- CI visual baselines refreshed after header language switch rollout:
  - `tests/visual.spec.js-snapshots/home-desktop-chromium-linux.png`
  - `tests/visual.spec.js-snapshots/home-mobile-chromium-linux.png`
- Slider image loading hardening (no visual/copy changes):
  - Home hero slides now load WebP as primary source with JPG fallback in `index.html` and `en/index.html`.
  - Revolution slider boot now enables `spinner:"off"` and lazy load flags in `js/main.js`.
- Typography delivery hardening:
  - `fonts/montserrat-fonts.css` now self-hosts `Montserrat` (`400/700`) with `font-display: swap`.
  - Google `Montserrat` remote stylesheet requests removed from public HTML pages; `Droid Serif` remains remote.
- Cross-platform visual baselines refreshed after typography and slider loading updates:
  - `tests/visual.spec.js-snapshots/*-chromium-darwin.png`
  - `tests/visual.spec.js-snapshots/*-chromium-linux.png`

### Fixed
- GitHub Actions quality gate failure caused by missing Linux visual snapshots.
- GitHub Actions quality gate failure (2026-03-09 run) caused by Linux home snapshot height drift (`+28px desktop`, `+56px mobile`) after nav updates.
- Intermittent quality drift caused by external font dependency and visual snapshot desync after performance hardening.
- Production redirect loop on English home (`/en/`) caused by a forced self-redirect rule in `_redirects`:
  - removed `/en /en/ 301!` and aligned `scripts/check-netlify-config.mjs`.
- Lighthouse threshold instability on `/` (Performance 0.89) by reducing critical image payload while keeping visual/copy freeze.
- Layering bug in "¿Cómo trabajamos en Elm St.?" section:
  - `.sec-choose .choose-tab` no longer overlays the fixed header while scrolling.
- External link checker stability:
  - allowlist updated for `https://instagram.com/monicamontufarq` anti-bot responses.
- Production captcha activation:
  - `/.netlify/functions/runtime-config` now returns configured Turnstile site key in production.
  - `/.netlify/functions/verify-turnstile` rejects missing tokens as expected (`Missing captcha token.`).
- Netlify form POST hardening:
  - Added explicit root rewrite rule (`/ /index.html 200`) as mitigation while diagnosing production `POST /` failures.
  - Added hidden Netlify "shadow form" in ES/EN home routes to force form detection at deploy-time.
  - Removed catch-all redirect `/* /404.html 404` to avoid intercepting non-GET requests before Netlify Forms processing.
  - Final mitigation: moved final submit flow to `/.netlify/functions/submit-contact`, removing runtime dependency on Netlify Forms detection.
- Sentry browser boot sequence:
  - Fixed loader flow for `js.sentry-cdn.com` by supporting `Sentry.onLoad(...)` + `Sentry.forceLoad()` before `Sentry.init(...)`.

## [2026-03-08]

### Added
- Netlify infrastructure files: `netlify.toml`, `_redirects`, `_headers`.
- Netlify-compatible entry pages: `index.html` and `404.html`.
- Node runtime pin for local consistency: `.nvmrc` (`20`).
- LLM discovery file for crawlers/agents: `llms.txt` + uppercase mirror `LLM.txt`.
- Bilingual public routes (EN):
  - `en/index.html`
  - `en/about.html`
  - `en/portfolio.html`
  - `en/contact.html`
- Manual QA trackers in CSV format:
  - `qa/qa-desktop.csv`
  - `qa/qa-mobile.csv`
- Full quality suite and tooling:
  - Playwright E2E, accessibility (axe), and visual regression.
  - Lighthouse CI with score thresholds.
  - Link/mixed-content checker, HTML/JS/CSS linting, Netlify config checks.
- CI pipeline: `.github/workflows/quality-gate.yml` with blocking checks.
- Project governance docs:
  - `PRD.md`, `IA-RULES.md`, `ARCHITECTURE.md`, `ROADMAP.md`, `BACKLOG.md`, `AGENTS.md`.

### Changed
- Contact form migration from legacy PHP endpoint to Netlify Forms-compatible flow.
- Domain references updated to `elmst.ibaifernandez.com` in robots/sitemap/url lists.
- Accessibility hardening:
  - `axe` checks now enforce `color-contrast` (exception removed).
  - Minimal contrast corrections in critical home sections to satisfy WCAG AA.
- Bilingual SEO and routing hardening:
  - Canonical + `hreflang` ES/EN wiring in ES and EN routes.
  - `_redirects`, `sitemap.xml`, `sitemap.html`, and `urllist.txt` updated with EN URLs.
  - `check-links` and lint scope expanded to include `en/*.html`.
  - E2E, a11y, and Lighthouse coverage extended to EN routes.
- Security hardening in links/resources:
  - `http://` dependencies replaced by `https://` where applicable.
  - safer `rel` attributes for external links.
- Performance hardening:
  - Deferred/non-blocking loading for non-critical fonts/CSS/analytics.
  - JPEG asset compression on high-weight media used by critical routes.
  - Guard clauses added in `js/main.js` for optional plugins to avoid runtime breaks.
- Documentation updated with bilingual strategy and migration status.
- LLM crawler discovery canonicalized:
  - `llms.txt` is canonical.
  - `_redirects` now enforces `/LLM.txt -> /llms.txt` (301).
- CI now reads optional Lighthouse GitHub token from repository secret:
  - `LHCI_GITHUB_APP_TOKEN` in `.github/workflows/quality-gate.yml`.
- CI workflow now supports manual dispatch:
  - `workflow_dispatch` enabled in `.github/workflows/quality-gate.yml`.
- CI push trigger now includes plain `codex` branch in addition to `codex/**`.

### Removed
- Legacy PHP form handlers:
  - `php/submit.php`
  - `php/submit-original.php`
- Unused Google Maps script blocks from pages where map was not present.

### Fixed
- Broken/malformed links (including duplicated protocol URLs).
- Missing asset for under-construction page (`images/en-construccion.jpg`).
- Multiple mixed-content risks detected in initial audit.
- External link checker stability for anti-bot URLs (allowlist for non-deterministic 3rd-party endpoints).
- Local Lighthouse failure caused by legacy Node 18 shell context.
