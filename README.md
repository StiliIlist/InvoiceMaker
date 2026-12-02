# InvoiceMaker — Invoice Workflow Prototype

**Supporting portfolio project | Business process automation**

A browser-based invoice generator exploring company details, invoice settings, item entry, actions and saved invoice workflows.

## Review
Open [index.html](index.html) from a local copy in a browser. The source references SheetJS through a CDN. Test invoice calculations, saving and any export actions with fictional records before use.

## Limitations
Not a certified accounting, tax or billing system. Persistence, exports, rounding, duplicate handling and data security have not been independently tested. Do not enter actual client information into a public demo.

## Featured operations management portfolio
[Explore the curated portfolio](https://github.com/StiliIlist/vendor-scaled-operations-lab-Select-Public./blob/main/PORTFOLIO.md).


## Architecture, calculation and known control gap

[index.html](index.html) contains the interface, IndexedDB persistence and SheetJS-based Excel export. No separate source or test files are present.

Source review shows subtotal = sum(quantity × rate); saved invoice tax = subtotal × default tax rate / 100. Exported line items instead calculate tax using each item's tax rate. This can produce inconsistent line and invoice totals when tax rates differ. **Do not use this prototype for real invoices until reconciled.**

Example: two $100 lines, one taxed at 10% and one at 0%, with default tax 10%. Line taxes total $10, but the saved invoice rule gives $20. Expected correct total under the per-line tax assumption is $210, not $220. Tax applicability itself depends on the transaction and jurisdiction.

### Proposed acceptance tests
Reconcile line, subtotal, tax and grand totals across save, reload and export; test mixed rates, zero quantity, decimals, duplicate invoice IDs, deletion and invalid values. Use fictional records. No accounting compliance or production readiness is claimed.
