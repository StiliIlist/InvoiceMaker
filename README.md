# InvoiceMaker — Invoice Workflow Prototype

**Supporting portfolio project | Business process automation**

A browser-based invoice generator exploring company details, invoice settings, item entry, actions and saved invoice workflows.

## Management case brief
**Situation / task:** Maintain consistent per-line tax calculations across saved and exported invoices.

**Analysis / solution:** Shared rounded-cent calculations and local database persistence.

**Recommendation / illustrative result:** Mixed-tax example: $100 at 10% plus $100 exempt = $210 total.

**Validation and lessons:** Browser smoke passed previously; concurrency, tax treatment and export reconciliation require additional work.

[Continuous improvement history](IMPROVEMENT_LOG.md)

## Review
Open [index.html](index.html) from a local copy in a browser. The source references SheetJS through a CDN. Test invoice calculations, saving and any export actions with fictional records before use.

## Limitations
Not a certified accounting, tax or billing system. Persistence, exports, rounding, duplicate handling and data security have not been independently tested. Do not enter actual client information into a public demo.

## Featured operations management portfolio
[Explore the curated portfolio](https://github.com/StiliIlist/vendor-scaled-operations-lab-Select-Public./blob/main/PORTFOLIO.md).


## Architecture, calculation and known control gap

[index.html](index.html) contains the interface, IndexedDB persistence and SheetJS-based Excel export. No separate source or test files are present.

Pre-fix source review showed subtotal = sum(quantity × rate); saved invoice tax = subtotal × default tax rate / 100. Exported line items instead calculate tax using each item's tax rate. This previously could produce inconsistent line and invoice totals when tax rates differ. **Do not use this prototype for real invoices until reconciled.**

Example: two $100 lines, one taxed at 10% and one at 0%, with default tax 10%. Line taxes total $10, but the saved invoice rule gives $20. Expected correct total under the per-line tax assumption is $210, not $220. Tax applicability itself depends on the transaction and jurisdiction.

### Proposed acceptance tests
Reconcile line, subtotal, tax and grand totals across save, reload and export; test mixed rates, zero quantity, decimals, duplicate invoice IDs, deletion and invalid values. Use fictional records. No accounting compliance or production readiness is claimed.


## Quality update — December 2026
The previous mixed-tax inconsistency is addressed in source: save and direct download use shared line-level cent rounding, and Excel export checks stored totals against the same rules. Historical inconsistent records are blocked from export rather than rewritten. Company metadata and invoice-date-based due dates are preserved for new records; save success is reported on transaction completion. Isolated arithmetic checks: mixed tax $210, zero quantity $0, fractional price $1.08, negative quantity rejected. Full browser/IndexedDB/export tests, tax policy, invoice numbering concurrency and input security remain unverified.

## Continuous improvement history
[Improvement log](IMPROVEMENT_LOG.md) — dated changes, scoped QA evidence, unresolved defects and next actions.
