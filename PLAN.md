# Data Hygiene Auditor — Current Work Plan

The current arc of work. Updated when the arc changes, not every
session. For session-by-session state, see HANDOFF.md.

---

## Goal

Improvement pass (2026-12-16): fix the 2026-09-23 audit's critical and
important findings and the code-review findings on those fixes.

## Why this arc, why now

/improve batch run on 2026-12-16 (review was due 2026-12-22). No owner
interview; the open items in HANDOFF.md and the 2026-09-23 audit stood in for
owner concerns. The critical item: pandas' default `na_values` hid every
`N/A`/`NULL`/`None` placeholder from the detector.

## Business question this arc answers

Does the auditor report the placeholder floods, missing data and report files
it promises, on real files as well as in unit tests?

## Tasks

- [x] `load_sheets()` keeps word placeholders as text; machine sentinels
      (`nan`, `#N/A`, `<NA>`) stay missing.
- [x] Placeholders still count as missing for completeness (null analysis,
      schema and rule `max_missing_pct`).
- [x] Placeholders are reported once: not also by the mixed-format check,
      any wrong-purpose branch, or the profile's numeric-range bar.
- [x] Ship `reporting/fonts/*.woff2` in the wheel.
- [x] Directory/glob runs give each input unique report names (path-based,
      case-insensitive).
- [x] Rules, schema, baseline and JSON outputs opened as UTF-8.
- [x] HTML report stops using Red-42 as a background fill; strict xfail
      removed from the pinning test.
- [x] Regenerate samples; README, samples/README, snapshot test agree (67 / 12).
- [x] CLAUDE.md gets a project description, stack and layout.

## Out of scope for this arc

- Release to PyPI (owner: publishing). The woff2 fix only reaches users then.
- Per-file `overall_score` is an unweighted mean of sheet scores while the
  multi-file score is row-weighted (owner: moves published scores).
- `samples/output/screenshots/*.png` still show the 1.3.1 figures and red
  badge fills; recapture needs a browser screenshot run.
- UTF-8 test only fails on a non-UTF-8 locale (Windows); CI on Linux passes
  either way. No locale-forcing test yet.
- Font packaging test skips below Python 3.11 (needs `tomllib`).
- `run_multi_audit` keys results by basename (`core.py`), so same-named files
  in different folders collide in the library API's multi-file dict.
- Results/schema files carry no format version, so `--baseline` can't tell a
  tool change from a data change (CHANGELOG upgrade note instead).
- Two-letter value `NA` (North America, Namibia) is now a placeholder finding.

## Definition of done for this arc

- [x] `N/A` in a real CSV/xlsx produces a `placeholder_value` finding
      (test_na_placeholder_is_reported_from_a_real_file).
- [x] A column of `NULL` is still 100% missing and trips `max_missing_pct`.
- [x] Built wheel contains both woff2 files (checked by building it).
- [x] Directory run over east/data.csv + west/data.csv writes two report sets.
- [x] `test_red_42_is_never_a_background_fill_in_the_generated_css` runs
      without xfail and passes.
- [x] ruff, mypy and pytest (CI commands) pass: 286 passed.

---

## Arc history

When an arc completes, archive its goal, completion date, and outcome
here. Then start a new arc above. Provides continuity without bloating
the active plan.

### [Date completed] — [Goal]
- Outcome: [what shipped or what was decided]
- Tag: [git tag if one was created]

---

## Improvement history

Track when this project was reviewed and improved via /improve.
Each entry records what was found, what was fixed, and when to
check again.

<!-- Entries are added by /improve — don't delete this section -->

### 2026-09-23 — Audit (health check only)
- **Findings:** 1 critical, 5 important, 4 nice-to-have
- **Top concerns:** `load_sheets()` reads CSV/Excel with pandas default `na_values`, so `N/A`, `NA`, `NULL`, `None`, `null` and empty strings become NaN before detection — the README-advertised `N/A` placeholder detector never fires on real files and `blank_count` is always 0 (unit tests pass because they feed in-memory Series). Directory mode writes reports by file stem, so same-named files in different subfolders (or `data.csv` + `data.xlsx`) silently overwrite each other's reports. The woff2 report fonts under `reporting/fonts/` are not in `package-data`, so pip-installed HTML reports likely lose brand fonts silently; the Red-42 background-fill defect (strict xfail since 2026-07-28) is still open.
- **Other findings:** per-file `overall_score` is an unweighted mean of sheet scores while the multi-file score is row-weighted; CLAUDE.md has no project description/stack; HANDOFF.md last entry 2026-07-28 (1.3.0 release, client-mode merge, font re-vendor unlogged); PLAN.md was missing (created by this audit); rules/schema/baseline JSON opened without `encoding='utf-8'`; two stale unmerged `origin/claude/*` branches from May; ruff/mypy not installed in local `.venv`.
- **Checks run:** pytest 267 passed, 1 xfailed (temp dirs redirected inside repo). Manual security / code-quality / data-correctness pass replaced the automated /security-review, /ce:review and data-science-reviewer (not available in this batch run).
- **Action taken:** Audit only — no fixes this session
- **Next review:** 2026-12-22

### 2026-12-16 — Improvement pass
- **Trigger:** scheduled review (/improve batch 2026-12-16; due 2026-12-22)
- **What was reviewed:** code, tests, packaging, workflow files, samples;
  ce-code-review (8 reviewers, report-only) on the fixes; gitleaks history.
- **What was fixed:** NA-string loading (placeholders reported, sentinels
  still missing, placeholders still count as missing, no double reports);
  woff2 fonts in the wheel; unique report names for same-stem inputs; UTF-8
  JSON I/O; Red-42 fills in the HTML report; samples + README figures;
  CLAUDE.md description. Branch `claude/improve-2026-12-16`.
- **Deferred:** PyPI release and per-file score weighting (owner); stale
  screenshots; locale-forcing UTF-8 test; see Out of scope.
- **Next review:** 2027-01-13
