# InvoiceMaker — Continuous Improvement Log

This retrospective records work completed through December 1, 2026 (Pacific time). Entries summarize verified repository changes; dates are retrospective reporting dates, not asserted original implementation timestamps. Git history retains individual commit dates. Future entries should include date, problem, change, evidence, outcome and next action.

## 2026-12-01 — Documentation and baseline (Define / Measure)
Identified inconsistent default versus per-line tax, missing saved metadata and premature save confirmation.

## 2026-12-01 — Corrective actions and validation (Analyze / Improve)
Unified line-level cent calculations, guarded inconsistent historical exports, preserved company metadata, corrected due-date basis and transaction success reporting; added browser QA for mixed taxes and persistence.

## 2026-12-01 — Quality evidence (Control / Check)
- [Recorded QA execution](https://github.com/StiliIlist/InvoiceMaker/actions/runs/46789924792): **success**.
- Tested revision: `0ee07b87ee3e58fe7d19790b75db3b58352c22b4`.
- Scope: Browser QA. A successful scoped test is not a production-readiness certification.

## Open actions (Act)
Browser smoke passed; full export reconciliation, invoice-number concurrency, tax policy and input security remain open.

## Maintenance protocol
Use Git commits and linked test runs as evidence. Record new defects, changes, acceptance criteria and outcomes; distinguish implemented, tested, failed and pending work. Preserve original data and do not suppress errors to obtain a passing result.
