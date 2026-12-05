# Project Report Creator — Beta 1.2 QA

This branch is a **test build**. It is not deployed from `main`.

## Scope
- Exact monetary inputs to 0.01 lakh (₹1,000), using integer units rather than floating-point tolerances.
- Exact cost/funding comparison and shortfall or surplus display.
- Total funding, upfront funds and startup gap calculated separately; confirmed back-ended subsidy deferred, CC/OD kept separate.
- Page-one risk highlights and figure-adjacent term-loan-only DSCR warnings.
- Five-year aggregate ratio, years below 1.00×, Year-5 outstanding and repayment years beyond the model horizon.
- Browser print stylesheet: retain table headings with tables, repeat headers, avoid clipped 6-column rows.
- Invalidate stale print/HTML export; protect direct browser printing.
- Import existing Beta 1.1 draft JSON with unchanged schemaVersion=1.
- No balance-sheet model, cash-flow statement or detailed working-capital assessment (reserved for V2).

## Acceptance tests
**24 browser-logic checks passed** on the test branch.
- Change promoter contribution ₹15.00 lakh → ₹14.99 lakh: displays ₹1,000 shortfall and blocks export.
- Cost ₹50 lakh; promoter ₹10 lakh; term loan ₹30 lakh at 11% for 7 years; unsecured ₹6 lakh; confirmed back-ended subsidy ₹4 lakh; annual sales growth −10%: total funding ₹50 lakh, upfront ₹46 lakh, gap ₹4 lakh, monthly EMI ₹51,367, Year-5 outstanding ₹11.02 lakh, five-year aggregate **term-loan-only** DSCR **0.98×**, Years 4 and 5 below 1.00×. Unmodelled Years 6 and 7 disclosed.
- Zero and near-zero interest rates remain finite; no Infinity or NaN in generated report.
- Blank, invalid and overprecision inputs are rejected; mismatched funding blocks output.
- Changing any input invalidates both print and HTML export; a bypassing direct change is caught by the pre-export signature check.
- Beta 1.1 draft JSON imported with the identical input-field list and schemaVersion=1.

## PDF layout check (provisional)
A representative A4 HTML/CSS report fixture was rendered via WeasyPrint and inspected. In that print-engine smoke test, the five-year section heading stayed on the same page as its table header and first row; table headers repeat on continuation pages; the six columns fit within A4. **This is not device-level verification of the actual generated browser PDF.**

## Manual acceptance required before merge
- [ ] Android Chrome: verify mobile inputs, report layout and no clipped or sideways-scrolling content.
- [ ] Android Chrome print/save PDF: section 8 heading plus first data row on same page, repeated headers on page continuations.
- [ ] Desktop Chrome print/save A4 PDF: headings stay with tables, all six columns visible.
- [ ] Long descriptions and borrower names do not clip or split awkwardly.
- [ ] Authentic Beta 1.1 saved draft imports and generates successfully on real devices.
- [ ] Edits following generation disable export until report is regenerated.
- [ ] Inputs and drafts stay on-device.
- [ ] **Do not merge to main until manual browser/PDF verification has passed.**

## Out of scope
The linked projected balance sheet, cash-flow statement and detailed working capital model belong in Version 2.

The Loan Document Checklist Generator's Tamil-name direct PDF export is tracked separately in [issue #2](https://github.com/practicalknowledgehub/practicalknowledgehub.github.io/issues/2). Until corrected, use and visually verify **Print / Save as PDF** for Tamil names.
