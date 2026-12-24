# Mechatronics-Continuum handoff

Maintain the local-first mechatronics learning workbench and its persisted learner progress.

## 24 December 2026 | Patch the offline build and browser tests

The offline build uses Vite 7.3.8. Browser tests use jsdom 28.1.0 with parse5 8.1.1. The lockfile also updates semver to 6.3.2. Existing learner progress is unaffected. The updated npm lockfiles returned no known vulnerabilities in the 24 December audit.

## 12 December 2026 | Offline build

Updated the build dependencies and scoped the Glob override to Workbox. No application code, lesson content, saved progress or runtime package version changed. Git now checks out text sources with LF line endings so the Prettier check is consistent on Windows.

The clean install, formatting, lint, type check, content and curriculum checks, 12 tests and production build passed. Chrome passed three browser checks. The mobile navigation test only runs on mobile. Check the generated service worker and cache list when updating Workbox.

## Work at 5 November 2026

Source baseline: [main at 8a907e14](https://github.com/Sajeevanveeriah/Mechatronics-Continuum/commit/8a907e1461065c54485e6accca77c95e1b3330b5). Use the linked revision to distinguish these changes from later work.

- fix: patch vulnerable dependencies ([fdb8e26c](https://github.com/Sajeevanveeriah/Mechatronics-Continuum/commit/fdb8e26cbfc909e727dbb044ee10af1023922d22), 26 Oct 2026).
- Fix mobile navigation overlay target ([86a4686b](https://github.com/Sajeevanveeriah/Mechatronics-Continuum/commit/86a4686b8933fd2a50c0f1af4bfaa7c1ec37dc82), 28 Aug 2026).

## Resume here

Check a saved learner record across reload and export/import when changing persistence. Review the open maintainer-map work before duplicating it.

1 open pull request at the baseline. Recent work: [#3](https://github.com/Sajeevanveeriah/Mechatronics-Continuum/pull/3) Add maintainer map and persistence documentation. [Current list](https://github.com/Sajeevanveeriah/Mechatronics-Continuum/pulls).

## Files and checks

[README.md](README.md), [package.json](package.json), [index.html](index.html).

Local commands declared in [package.json](package.json): `npm run typecheck`, `npm run lint`, `npm run test`. Record the command and result against the revision tested.

Start with [.github/workflows/ci.yml](.github/workflows/ci.yml) for hosted check definitions. Confirm the run belongs to the commit under review.

At the source revision, GitHub reported success across 2 check or status entries. [View checks](https://github.com/Sajeevanveeriah/Mechatronics-Continuum/commit/8a907e1461065c54485e6accca77c95e1b3330b5/checks).

## Next handoff

When pausing, replace the dated snapshot with the active branch or revision, what changed, the checks actually run and their results, and the first unfinished action. Record any blocker or decision the next person needs. Keep private data and credentials out of this file.
