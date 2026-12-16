# DECISIONS

Durable choices with rationale. Most recent on top.

### 2026-12-16 — Placeholder words load as text, count as missing, are reported once

- **Why:** pandas' default `na_values` turned `N/A`, `NA`, `NULL`, `None`,
  `n/a`, `null` into NaN, so the README-advertised placeholder detector never
  fired on a real file. Letting them through exposed every other detector to
  them; code review found double reports in mixed formats, currency and
  completeness gates going quiet.
- **Scope (every surface that sees cell values):**
  - `core.load_sheets` (CSV, TSV, every xlsx sheet): `keep_default_na=False`,
    `na_values=_NA_SENTINELS` (pandas' list minus those six words). Machine
    sentinels `nan`, `#N/A`, `<NA>`, `1.#IND` family stay NaN.
  - `detection.analyze_nulls` and `rules.evaluate_rule` (`max_missing_pct`):
    the six words count as missing (`placeholder_count`); schema
    `max_missing_pct` reads `analyze_nulls`, so it follows.
  - `detection.analyze_placeholders` is the only detector that reports
    `PLACEHOLDER_RE` matches. `analyze_mixed_formats`, `analyze_wrong_purpose`
    (name, currency, email, id, categorical) and the `_compute_profile`
    numeric-range ratio (currency, id) all drop them first.
- **Do not:** add a detector or profile statistic that reads cell values
  without deciding, in that function, whether `PLACEHOLDER_RE` matches are
  dropped; do not put a string in both `MISSING_PLACEHOLDERS` and
  `_NA_SENTINELS` (it would be NaN before any detector sees it).
- **Safe default taken for the owner:** none needed; this restores advertised
  behaviour. Sample figures moved 59 -> 67 issues (messy), 11 -> 12 (realistic,
  score 67 -> 66); README updated with them.

### 2026-12-16 — Report names: stem when unique, path-based on collision

- **Why:** directory/glob runs wrote `<stem>_audit_report.*`, so
  `east/data.csv` and `west/data.csv` overwrote each other silently.
- **Scope:** `cli._report_basenames` for HTML, xlsx, PDF and `--json` output.
  Stems compare casefolded (NTFS/APFS are case-insensitive); colliding inputs
  are named from the path relative to the inputs' common folder plus the
  extension; a numeric suffix never reuses a taken name. Single-file runs keep
  the plain stem. Not covered: `core.run_multi_audit` keys its result dict by
  basename (library API) — logged in PLAN Out of scope.

### 2026-12-16 — HTML report: Red-42 is ink only

- **Why:** design system rule (Red-42 is text and 1px rules, never a fill);
  pinned by a strict-xfail test since 2026-07-28.
- **Scope:** High severity badge, High-band sheet chip, active High filter
  button use Red-95 surface + Red-18 (`palette.RED_18`, `#7a0906`) text, the
  convention `pdf.py` and `excel.py` already used. The completeness bar is a
  data mark, so its worst band uses Tokyo-40, the negative pole of the DS
  divergent palette (my call; no DS rule names a bar colour). Red-42 stays as
  text, 1px/3px borders and the score-ring stroke.

### 2026-12-16 — Safe defaults taken for the owner (/improve batch)

- No PyPI release, version bump, push or merge: publishing is the owner's call.
- Per-file `overall_score` weighting left as is (unweighted mean of sheets);
  changing it moves published scores.
- No branch deleted: `origin/claude/priceless-dewdney-03ea4c`,
  `origin/claude/youthful-vaughan-3f51e1`, `origin/sync-pc-commits` are
  unmerged and left alone.

### 2026-12-09 — Tag releases by SHA on origin/main, never on local HEAD after a pull

- **Why:** Local checkouts here diverge (parallel sessions, other machines).
  Tagging local HEAD after `git pull` can put unpushed or merge commits into a
  PyPI release. Tagging the reviewed "Release x.y.z" commit by SHA after
  `git fetch` is exact and leaves the working tree alone.
- **Scope:** Every version tag that triggers `publish.yml`.
- **Do not:** Run `git tag vX.Y.Z` with no commit argument. Do not pull to
  prepare a release. Check `git show <sha>:pyproject.toml` for the version
  before tagging.


### 2026-08-07 — HTML/PDF report byte-nondeterminism (fixed 2026-08-10)

Two distinct sources made the same input produce different report bytes
run-to-run. Both are now fixed; a third (the xlsx envelope) is a documented
residual.

- **Source 1 — set-iteration order (FIXED).** The HTML renderer built each
  field's `data-severities` attribute from a Python `set`, so it emitted in
  hash order (`"Low Medium High"` vs `"High Low Medium"`). Now sorted to a
  fixed High>Medium>Low order before emitting (`reporting/html.py`).
- **Source 2 — generation timestamp (FIXED).** `core.py` set `audit_timestamp`
  from `datetime.now()` — shown in the HTML/PDF header and footer — a
  wall-clock value that changes every run. It now honors `SOURCE_DATE_EPOCH`
  (the reproducible-builds standard): when set, the timestamp is derived from
  that UTC epoch; otherwise it stays wall-clock. Committed samples are
  regenerated with `SOURCE_DATE_EPOCH=1785888000` (2026-08-05, the 1.3.0
  release date) — see `scripts/regenerate_samples.sh`.
- **Correction to the original note.** The first version of this entry said
  `PYTHONHASHSEED=0` produced a byte-identical diff. That cannot be the whole
  mechanism — a wall-clock timestamp survives any hash seed. Either the two
  compared runs happened to land in the same second, or that comparison masked
  the timestamp line. Source 2 is why a hash-seed pin looked sufficient and
  was not.
- **Residual — xlsx envelope (NOT fixed).** openpyxl stamps wall-clock times
  into `docProps/core.xml` `modified` (it overrides a pinned value at save) and
  into every zip member's mtime. The findings workbook's *content* is otherwise
  reproducible, but its raw bytes are not byte-lockable without openpyxl-specific
  surgery (rewriting the zip corrupts the file — attempted and reverted).
- **Verify:** generate twice in separate processes with `SOURCE_DATE_EPOCH` set
  and no `PYTHONHASHSEED`; the `.html` and `.pdf` bytes match.
- **Do not:** add a byte-lock on the `.xlsx` output; do treat `.html`/`.pdf` as
  reproducible only when `SOURCE_DATE_EPOCH` is pinned.

### 2026-07-27 — Spreadsheet outputs must sanitize formula injection
- **Why:** The `.xlsx` findings file and `--export-fixes` CSV are marketed
  as email-ready deliverables and embed user-supplied sheet names, column
  headers, and cell values. Any value starting with `=`, `+`, `-`, `@`, or
  a tab/CR executes as a formula when a recipient opens it (HYPERLINK/
  WEBSERVICE exfiltration, legacy DDE). openpyxl confirmed to write leading
  `=` as a live formula.
- **Scope:** Every string written to an Excel or CSV output. Route it
  through `core.sanitize_spreadsheet_cell()`.
- **Do not:** Write raw user-derived strings into a spreadsheet cell. HTML
  and PDF are exempt (they already escape via `html.escape` / saxutils).

### 2026-07-27 — Cross-output display logic lives in one core producer
- **Why:** Issue wording, health-score bands, and per-sheet issue counts
  were each duplicated across the HTML, PDF, Excel, API, and trend outputs
  and had drifted (divergent wording, repeated 90/70/40 thresholds). One
  source keeps every renderer in sync.
- **Scope:** `issue_headline()` (issue text), `score_band()` (band
  boundaries + `score_label`), `count_sheet_issues()` (per-sheet tally),
  `combine_overall_score()` (row-weighted multi-file score) — all in
  `core`.
- **Do not:** Re-implement per-issue-type text, re-test the 90/70/40 band
  thresholds, or re-count issues inside a renderer. Compose from the core
  helper and apply only medium-specific markup/colours locally.

### 2026-07-27 — `git fetch` before committing on `main`
- **Why:** This repo is worked from more than one machine. Starting a
  session on a stale local `main` produced 15 commits that then rejected on
  push against a remote already at v1.1.5; the rebase was recoverable but
  avoidable.
- **Scope:** Any session that will commit to `main`.
- **Do not:** Assume the local `main` is current — `git fetch` (or check
  divergence) at session start before doing work.
