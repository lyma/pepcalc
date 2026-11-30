# AGENTS.md

## Shape of the repo

PepCalc — offline-first, Portuguese (pt-BR) PWA for peptide reconstitution/dilution math. Three files, no build step, no dependencies, no test or lint config, no git history:

- `index.html` — all markup, CSS, and app logic in one inline `<script>`.
- `manifest.json` — PWA metadata; icon is an inline `data:image/svg+xml` URL.
- `sw.js` — service worker, cache-first with background network update.

## Run and verify

- Open `index.html` directly for UI/math checks; nothing to install or build.
- For service worker, install prompt, clipboard, or offline checks, serve the repo root: `python3 -m http.server 8000`, then use `http://localhost:8000`. On `file://`, SW registration is silently swallowed by `.catch(() => {})` and clipboard/download APIs are unreliable.
- No automated tests exist. Verify manually across the five tabs (Reconstituição, Reversa, Otimizador, Conversor, Spray Nasal), including the result metrics and alert states.

## Gotchas

- `sw.js` `CACHE_VERSION` controls old-cache cleanup; bump it when shipping changed cached files. `ASSETS_TO_CACHE` is explicit — new files are not cached until added there.
- DOM `id`s are the only HTML↔JS wiring. Renaming one input means updating its `getElementById` calls, its listener list, and its result elements in the same script.
- Dose unit selects convert their field through `bindDoseUnit(selectId, inputId, recalc)` at the end of the inline script; register any new mcg/mg select there.
- Internal math uses mg, mL, mg/mL; U-100 means 1 mL = 100 units. `toMg()` handles mcg→mg. Display uses `toLocaleString('pt-BR')` (comma decimals) — do not switch to dots.
- `#r-preset` values are `vial,water,dose` CSV strings and force the dose unit to mcg; keep that shape when adding presets.
- Keep the educational/laboratory-use disclaimer banner and the disclaimer line in the generated share PNG (`buildShareSvg`): this is explicitly not medical advice.
- No backend or user-data persistence; the only local storage is the service worker's Cache Storage.
