# Project Status (harness)

Flywheel extension app: one high-level status view across projects for data managers, task managers and compute managers (Data / Tasks / Compute lenses).

- **Contains no data.** All demo data is synthetic and generated in the browser. Live mode reads Flywheel through the Extension SDK (GET only, plus job Retry with a confirm) with the signed-in user's permissions.
- Research use only; not validated.
- Demo outside Flywheel: open `index.html` (or this site with `?demo=1`).
- Source of record: `project-status-<version>-src.zip` in each release commit.

## 0.5.0 (2026-12-10)
- Shared app rail (fw-apps.js) to switch between the harness apps.
- The launching project loads first, before the site-wide project list (X8).
- Retry on "Failed, not yet re-run" rows: Retry, then Confirm; calls `POST /api/jobs/{id}/retry` (X3). The app now asks for ReadWrite scope for this one call.
- Source now lives in `src/` and `tools/` in git as well as the release zip.
