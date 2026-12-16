# FAILURES

What didn't work and why, so we don't repeat it. Most recent on top.

## 2026-12-16 — First NA-loading fix was scoped to the repro

**Tags:** detection, review

`keep_default_na=False, na_values=['']` made `N/A` reach the placeholder
detector (the audit's repro) and every test passed. Code review then found
four side effects on the surfaces beside it: completeness gates stopped
counting `NULL` columns as missing, machine sentinels (`nan`, `#N/A`) stopped
being missing at all, placeholders were double-reported by the mixed-format
check, and the currency-only dedup left id/name branches and profile ranges
exposed. Fixed in four follow-up commits; the scope is now enumerated in
DECISIONS 2026-12-16. Lesson: a loader change touches every consumer of the
values; list them before calling it done.

## 2026-12-16 — `**dict` kwargs into pandas broke mypy

**Tags:** tooling

Passing `keep_default_na`/`na_values` to `read_csv`/`read_excel` through a
`**na_opts` dict passed pytest and ruff but failed mypy (pandas-stubs can't
match an overload). Caught before push by running the full CI trio; fixed by
passing them as keywords (f02a91c).

## 2026-12-09 — "checkout main, pull, tag" release runbook on a diverged checkout

**Tags:** release, git

The release instructions were `git checkout main && git pull`, then `git tag
v1.3.1` on HEAD. The local checkout had 2 unpushed commits (Sept) and was 3
behind origin. `git pull` would have made a merge commit containing
unreleased work, and the tag would have shipped it to PyPI. Caught by
`git status -sb` showing `ahead 2, behind 3` before pulling. Fix: tag the
release commit on origin/main by SHA (`git tag v1.3.1 <sha>`), which needs no
pull and touches no local branch.


## 2026-07-27 — `python -m data_hygiene_auditor.cli` does nothing

**Tags:** cli, tooling

Running the package via `python -m data_hygiene_auditor.cli` imports the
module but never calls `main()` — there's no `if __name__ == '__main__'`
guard and no `__main__.py`. Also the CLI takes `--input`/`--output`
(output is a *directory*), not a positional path or `--format`. To drive
it in a script/test, call `data_hygiene_auditor.cli.main()` directly after
setting `sys.argv`, or use the installed `data-hygiene-audit` console
script.

## 2026-07-27 — review.yaml strict-loader pitfalls

**Tags:** ui-review, config

The `ui-review-skill` loader rejects `path: ""` (each route needs a
truthy path) — for a single static file, put the directory in `base_url`
and the filename in the route `path`. Also the default dev-marker pattern
`TODO|FIXME|HACK|XXX` fires false positives here because the reports embed
`(XXX) XXX-XXXX` phone masks; dropped `XXX` from the pattern.

## 2026-07-27 — the messy sample has no standalone fuzzy duplicates

**Tags:** tests, detection

De-brittling `test_includes_fuzzy_duplicates` into a hard assert revealed
that `sample_messy_data.xlsx` produces **zero** fuzzy duplicates — all its
near-duplicates are caught first as *phantom* duplicates (case/whitespace/
punctuation), and the fuzzy detector skips groups already covered by a
phantom group. The old `if has_fuzzy:` guard had been passing vacuously.
Fix: test `count_issues` with a synthetic fuzzy entry instead of assuming
the sample contains one.
