# AGENTS.md

## Shape of the repo

PepCalc — offline-first, Portuguese (pt-BR) PWA for peptide reconstitution/dilution math. No build step, no dependencies, no lint config, no git history:

- `index.html` — all markup, CSS, and app logic in one inline `<script>`.
- `manifest.json` — PWA metadata; icons are PNGs in `icons/`.
- `sw.js` — service worker: network-first for navigation, cache-first for other GETs.
- `icons/` — generated PNGs (`icon-192`, `icon-512`, `icon-maskable-512`, `apple-touch-icon`) and the 1200×630 `og-image` for link previews.

## Run and verify

- Open `index.html` directly for UI/math checks; nothing to install or build.
- For service worker, install prompt, clipboard, or offline checks, serve the repo root: `python3 -m http.server 8000`, then use `http://localhost:8000`. On `file://`, SW registration is silently swallowed by `.catch(() => {})` and clipboard/download APIs are unreliable.
- Automated math check: open `http://localhost:8000/?selftest=1`. The inline script logs `[PepCalc selftest] n/n ok`; failures are shown at the top of the page and in the title.
- Verify manually across the five tabs (Reconstituição, Reversa, Otimizador, Conversor, Spray Nasal), including the result metrics and alert states.

## Gotchas

- `sw.js` `CACHE_VERSION` controls old-cache cleanup; bump it when shipping changed cached files. `ASSETS_TO_CACHE` is explicit — new files are not cached until added there.
- Every change bumps the version in two places: the footer of `index.html` (`© 2026 by Lyma · vX.Y.Z`) and `CACHE_VERSION` in `sw.js` (`pepcalc-vX.Y.Z`). The footer is how the user confirms the deploy landed.
- `sw.js` serves navigations network-first with a cache fallback so a new deploy appears on the first reload; other GETs stay cache-first.
- Math lives in the pure `math` object (`reconst`, `reversa`, `nasal`, `convert`, `optimizer`) so `?selftest=1` can assert results without the DOM. Update the self-test when a formula changes.
- DOM `id`s are the only HTML↔JS wiring. Renaming one input means updating its `getElementById` calls, its listener list, and its result elements in the same script.
- Dose unit selects convert their field through `bindDoseUnit(selectId, inputId, recalc)` at the end of the inline script; register any new mcg/mg select there.
- Internal math uses mg, mL, mg/mL; U-100 means 1 mL = 100 units. `toMg()` handles mcg→mg. Display uses `toLocaleString('pt-BR')` (comma decimals) — do not switch to dots.
- `#r-preset` values are `vial,water,dose` CSV strings and force the dose unit to mcg; keep that shape when adding presets.
- Keep the educational/laboratory-use disclaimer banner and the disclaimer line in the generated share PNG (`buildShareSvg`): this is explicitly not medical advice.
- No backend or user-data persistence; the only local storage is the service worker's Cache Storage.
