# Changelog

All notable changes to IsAI are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow
[SemVer](https://semver.org/).

## [Unreleased]

### Fixed
- Packaging check unblocked: `twine` is now `>=7.0`. `hatchling` 1.32 emits
  `Metadata-Version: 2.5`, which `twine` 6.x rejects, so `twine check` failed on
  the wheel the build had just produced. The build backend is resolved outside
  the lockfile, so this began failing without any change to the project.
- The GUI no longer returns HTTP 500 when a job's state is requested in the
  moment between the journal file being created and its schema being committed.
  That window is invisible on a fast machine and reliably hit on a loaded one;
  it now reports the job as not-ready-yet, which the page already handles.
- Content-rule validation no longer rejects valid results over ordinary domain
  vocabulary. A percentage near "human" ("more than 90% of human clinical
  infections"), a bare "undetectable" ("undetectable serum IgA"), and the
  mandatory `limitations_note` disclaiming that the text was "written by a human
  or an AI" were all being read as authorship claims or evasion advice.
- The GUI document pane shows every paragraph that has text again. Documents
  that style no headings previously lost all section titles, table cells, and
  captions from the pane. Review scope and `--min-words` are unchanged.

### Added
- `isai review --retry-errors`: retry previously errored paragraphs in place
  instead of restarting the whole job. Resets those tasks to pending, reopens a
  completed job, and rebuilds the report from the journal.

## [0.1.0] — 2026-07-14

Initial release.

### Changed
- Paragraphs below the `--min-words` threshold (names, list stubs, title-page
  lines) are skipped entirely — no provider call, no report section, no GUI
  card — and reviewable paragraphs are renumbered 1..N. `isai rebuild` applies
  the same filtering to journals recorded before this change.
- GUI highlight colors are semantic: red = AI-associated indicator, green =
  counter-indicator, amber = quality issue, blue = citation, purple =
  suggestion.

### Added
- `isai export` / `isai import`: move a review between PCs as a single journal
  file (consistent snapshot via SQLite backup even mid-run); imported jobs are
  fully viewable in the GUI without the original .docx.
- `isai review`: paragraph-by-paragraph stylistic screening of `.docx` files via
  the user's own `claude` (Claude.ai subscription) or `codex` (ChatGPT) CLI.
- Crash-safe incremental Markdown report + authoritative SQLite journal with
  resume, reconciliation, and deterministic `isai rebuild`.
- Localhost-only web GUI (`isai gui`): drag-and-drop, live streaming results,
  exact-text highlighting with overlap splitting, filters/search, consensus
  view, job management.
- Provider modes: `claude`, `codex`, `auto`, `consensus` (second opinions with
  agreement classification, never averaging).
- Billing protection: subscription-auth verification, API-billed rejection by
  default, billing env-var scrubbing.
- `isai doctor` environment/provider diagnosis; `--live-test` opt-in.
- Executable mock provider CLIs and a full invariant test suite (Windows CI).
