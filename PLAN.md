# Data Hygiene Auditor — Current Work Plan

The current arc of work. Updated when the arc changes, not every
session. For session-by-session state, see HANDOFF.md.

---

## Goal

[One sentence — what "done" looks like for this arc.]

## Why this arc, why now

[One or two sentences. The reason matters when you come back in three
weeks and wonder why this was the priority.]

## Business question this arc answers

[One sentence. Direct connection to the project-level business question
in CLAUDE.md.]

## Tasks

Work in vertical slices — one section/feature end-to-end before moving
to the next. Visualizations get reviewed in their own slice, not
deferred to a polish phase.

- [ ] Specific, scoped, actionable
- [ ] Each one is a thing Claude Code could plausibly finish in one
      session
- [ ] If a task feels too big, break it down before adding it
- [x] Completed items stay struck or checked, so the trail is visible

## Out of scope for this arc

- Things explicitly NOT being done in this round
- Captures the decisions about what to defer
- Prevents scope creep mid-session

## Definition of done for this arc

- [ ] Specific, verifiable conditions
- [ ] Not "the prose is better" — "every section's executive summary
      has been reviewed and either approved or marked for domain
      insertion"
- [ ] When all of these are checked, the arc is done and a new PLAN.md
      arc gets defined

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
