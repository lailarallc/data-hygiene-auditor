# Data Hygiene Auditor

A linter for tabular data: reads Excel/CSV/TSV, detects mixed formats,
wrong-purpose fields, placeholder floods, nulls and phantom/fuzzy duplicates,
and writes an HTML report, an Excel findings file and a PDF. Published on PyPI
as `data-hygiene-auditor` (console script `data-hygiene-audit`).

## Stack

- Python >= 3.9; pandas, openpyxl, reportlab (see `pyproject.toml`).
- Dev: pytest, ruff, mypy, pandas-stubs. CI (`.github/workflows/ci.yml`) runs
  `ruff check .`, `mypy data_hygiene_auditor/`, `pytest -v`.
- Releases: tag `vX.Y.Z` by SHA on origin/main triggers `publish.yml`
  (see DECISIONS 2026-12-09).

## Layout

- `data_hygiene_auditor/core.py` loads files and orchestrates; `detection.py`
  holds the detectors; `reporting/` renders HTML/Excel/PDF; `cli.py` is the CLI.
- `samples/` holds committed showcase inputs and outputs; regenerate outputs
  with `scripts/regenerate_samples.sh` and update README figures with them.
- Git hooks live in `scripts/git-hooks` (`core.hooksPath`); pre-commit runs gitleaks.

## Serif display sizes — documented deviation

`data_hygiene_auditor/reporting/html.py` sizes its serif display type in `rem`
against a 16px root, so the steps land near the Lailara type scale without
hitting it:

| Selector | Size | Computed | Nearest DS token | Status |
|---|---|---|---|---|
| `h1` | 1.8rem | 28.8px | Benchmark value 28px | **Deviation** (rem scale) |
| `h2` | 1.4rem | 22.4px | Section title 22px | **Deviation** (rem scale) |
| `h3` | 1.1rem | 17.6px | Section title mobile 18px | **Deviation** (rem scale) |
| `.summary-card .number` | 2rem | 32px | Benchmark value 28px | **Deviation.** Hero counts; 28px collapses them into the card labels. |
| `.score-meta .score-label`, `.trend-banner .delta` | 1.3rem | 20.8px | none | **Deviation.** Sits in the DS "card / sub-section head" 18–20 band. |

This is a whole-file rem scale, not a handful of stray literals. Converting it
to px tokens is a typography pass on the generated report, not a find-replace —
the rem base also drives spacing and the report has no mobile step block.

The frame's `.ll-*` display classes are not available here: this generator emits
a self-contained HTML file and does not vendor `lailara-frame.css`.

Do not "fix" these to tokens mechanically.
