# HANDOFF

Session-to-session continuity for data-hygiene-auditor. Most recent entry on top.

## 2026-12-20 14:56

**What changed:** 1.4.0 is on PyPI: a file's score now weights its sheets by rows (PR #19, tag v1.4.0).

**Why:** Multi-file scores were already weighted by rows. Owner approved it as rulings item 4 (#135). This closes "Needs you" items 1 to 3 in the 2026-12-16 entry.

**State:** Messy sample 30 (was 42), realistic 66, 287 tests pass. A clean install from PyPI gives the same 30 and 67 issues. README screenshots retaken.

**Next:** Re-render the tool video on lailarallc.com, which still shows 42 and 59 issues.

---

## 2026-12-16 — /improve batch (subagent)

**Branch:** `claude/improve-2026-12-16`, worktree
`C:/Users/mssha/projects/published/data-hygiene-auditor-improve-2026-12-16`
(from origin/main `26eb5b3`). Local commits only: not pushed, not merged.

**Did:** fixed the 2026-09-23 audit's critical item (pandas `na_values`
swallowed `N/A`/`NULL`/`None`) plus the code-review findings on that fix;
shipped the woff2 fonts in the wheel; unique report names for same-stem
inputs; UTF-8 JSON I/O; Red-42 fills out of the HTML report (strict xfail
removed); regenerated samples (messy 67 issues, realistic 12); CLAUDE.md
description. ce-code-review (8 reviewers) ran on the fixes; confirmed findings
fixed. CI trio green: 286 passed (baseline 267 passed, 1 xfailed).

**Needs you:**
1. Release: the woff2 fix only reaches users in a new PyPI version.
   Recommend 1.4.0 (issue counts change on files with N/A placeholders).
2. Merge the branch (owner-gated in this batch).
3. Per-file `overall_score` is an unweighted mean of sheets; multi-file is
   row-weighted. Recommend row-weighting per file too (moves sample scores).
4. Design system conflicts with itself: § Destructive button uses Red-42 as
   a background, § Red says never a fill. Recommend Red-95/Red-18 or Red-30.

**Next:** recapture `samples/output/screenshots/*.png` (still 1.3.1 figures
and red fills); see PLAN.md Out of scope for the rest. Next /improve 2027-01-13.

## 2026-12-09 22:35

**Started from:** `9373ed0 Release 1.3.1` already on origin/main (version bumped), untagged. Local `main` had diverged: 2 unpushed September commits, 3 remote commits behind.

**Did:** Released **1.3.1 to PyPI**. Skipped the `git pull` step because local main had diverged; with the owner's yes, tagged `v1.3.1` on `9373ed0` by SHA and pushed the tag. Publish to PyPI run 48363293322: build, test, publish all green. Verified on the PyPI JSON API and the project page (wheel + sdist, 2026-12-09 17:35 UTC). The 2 local commits (gitleaks pre-commit hook, PLAN.md audit) reached origin through a `pull --rebase` + push run outside this session; origin main is now `33bb59e`. No code changes.

**State:** 1.3.1 live on PyPI. `v1.3.1` → `9373ed0`. `main` = origin/main = `33bb59e`. Open items from the 2026-09-23 audit in PLAN.md and the Red-42 fill xfail below are untouched.

**Next:** Run `git fetch` first. Work the 2026-09-23 audit findings in PLAN.md, critical first: pandas default `na_values` in `load_sheets()` swallows `N/A`/`NULL`/blank before detection. /improve review due 2026-12-22.


## 2026-07-28 — un-pinned defect, fix not written

`TestPaletteModule.test_severity_aliases_match` asserted `SEV_HIGH == RED_42`
and two siblings. `palette.py:29-31` defines those names *as* those aliases, so
all three were tautologies that could not fail for any palette. The first also
asserted the thing the design system forbids.

- [ ] **Red-42 used as a background fill.** `reporting/html.py:246,356` plus
      `_SHEET_COLORS`/`_OVERALL_COLORS` fill 23 severity badges, 2 sheet-score
      chips and 1 filter button with Red-42 — 5 CSS declarations. Red-42 is ink:
      text and 1px rules, never a fill. Port the convention `pdf.py:127` and
      `excel.py:68` already use: a Red-95 (`#fce8e7`) surface with Red-18 text.
      Test: `tests/test_branding.py` —
      `test_red_42_is_never_a_background_fill_in_the_generated_css`, marked
      `xfail(strict=True)`. It resolves the CSS custom properties before
      matching, so it catches `var(--high)` as well as the raw hex, and it
      XPASSes and fails the suite the moment the fills are ported. Do not
      remove the marker without doing the fix.

Also recorded this session: the serif display scale is rem-based and diverges
from the DS px steps — written up in CLAUDE.md as a deliberate deviation, not a
defect. No production logic changed. 262 passed, 1 xfailed.

## 2026-07-27 21:05

**Started from:** Local `main` at v1.1.4; ran `/improve` + code review + UI review on the package. (Remote had silently advanced to v1.1.5 on another machine — discovered at push time.)

**Did:** Fixed every Important + Critical review finding, one commit + regression test each — spreadsheet formula injection (Excel/CSV), fuzzy-fix row off-by-one, mixed-format inversion, empty-input scored-100 bug, unified multi-file score, full `cli.py` coverage, Excel custom-rule names, plus nice-to-have polish. Three refactors to single sources: `score_band()`, `issue_headline()`, `count_sheet_issues()`. Rebased onto the diverged remote (kept its 1.1.5 + realistic sample), regenerated both sample sets, released **1.2.0 to PyPI**, added `review.yaml`, fixed CHANGELOG links, deleted backup branch.

**State:** `main` synced with origin (`010cc7d`), 262 tests / ruff / mypy green, **1.2.0 live on PyPI**, tree clean. Two unrelated `claude/*` local branches untouched.

**Next:** Nothing outstanding — project stable at 1.2.0. Optional: clean up the `claude/*` local branches. Run `git fetch` first next session (remote may move from other machines).

## 2026-07-24 17:04

**Started from:** `main` on `5a49fb4` (gitleaks postgres rule + credential redaction), CI green. A harness-managed worktree needed teardown.

**Did:** Deregistered the `isolation: worktree` worktree (`recursing-saha-feebe6`) from git — `git worktree list` shows only the main checkout. Deleted merged local branch `ci-actions-node24` (remote already gone). No code changes.

**State:** `main` on `5a49fb4`, tree clean, ahead of `origin/main` by 1 unpushed commit. Branches `audit-fixes-2026-07` (ahead of remote by 1) and `claude/recursing-saha-feebe6` left untouched. CI green. The physical folder `.claude/worktrees/recursing-saha-feebe6` self-cleans when this session closes (Windows file lock while session runs inside it).

**Next:** Push `main` to origin (1 commit not backed up). Decide fate of `audit-fixes-2026-07` and `claude/recursing-saha-feebe6` — merge, keep, or delete.

## 2026-12-18 11:32

**What changed:** Placeholder detection fix merged: messy sample reports 67 issues (was 59), realistic sample 12 (was 11).

**Why:** Owner accepted the new counts 2026-12-18 (NEEDS-YOU #135).

**State:** Merged only. PyPI still serves 1.3.1; no version bump or tag.

**Next:** Owner decides on a 1.4.0 release.

---

## 2026-12-21 12:30

**What changed:** `permissions: contents: read` in every workflow that lacked it.

**Why:** OPEN-ITEMS #75. The code scan asks each workflow to say how little access its token needs.

**State:** Workflow files only; no app code or figure changed.

**Next:** Nothing open from this change.

---
