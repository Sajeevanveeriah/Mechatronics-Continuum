# Mechatronics-Continuum handoff

Maintain the local-first mechatronics learning workbench and its persisted learner progress.

## 26 December 2026 | Fix stray skip link and refine workbench UI

- Removed the stray unstyled `<a class="skip">` from `index.html` (which sat visibly at top-left, duplicating the styled `.skip-link` inside `src/main.tsx`).
- Loaded `Plus Jakarta Sans`, upgraded the palette from warm cream/hard shadows to cool architectural stone (`#f4f6f9`), pure white panels (`#ffffff`), night navy (`#0f1e33`) and cobalt (`#1d4ed8`), removed pre-heading ALL-CAPS eyebrows and the decorative square pathway badge, replaced middle dots and arrow glyphs, and bumped all micro labels to readable `>= 0.82rem` with tabular numerals.
- Verified clean `npm ci`, `npm run format` (Prettier), `npm run lint`, `npm run typecheck`, `npm test` (12/12 passed), `npm run build`, and headless Chrome desktop (`1440x900`) and mobile (`390x844`) renders with zero console errors, zero overflow and hidden-until-focus skip link.

## 24 December 2026 | Patch the offline build and browser tests

The offline build uses Vite 7.3.8. Browser tests use jsdom 28.1.0 with parse5 8.1.1. The lockfile also updates semver to 6.3.2. Existing learner progress is unaffected.

## Resume here

Check a saved learner record across reload and export/import when changing persistence.

## Files and checks

[README.md](README.md), [package.json](package.json), [index.html](index.html), [src/main.tsx](src/main.tsx), [src/style.css](src/style.css).

## Next handoff

When pausing, replace the dated snapshot with the active branch or revision, what changed, the checks actually run and their results, and the first unfinished action. Record any blocker or decision the next person needs. Keep private data and credentials out of this file.
