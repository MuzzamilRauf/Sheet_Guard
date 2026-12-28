# Workbooks

Excel financial models (`.xlsx`) used to research and test SheetGuard, for example DCF valuations, three-statement models and LBOs.

**The `.xlsx` files are not committed.** They are free templates licensed for personal use, so `.gitignore` excludes `workbooks/*.xlsx`. Each person downloads them from the sources below.

| File | Model type | Source | Sheets | Formulas | Links between sheets | Role in testing |
|---|---|---|---|---|---|---|
| `Free-Discounted-Cash-Flow-Valuation-Financial-Model-V4.5-Basic-Version.xlsx` | DCF valuation | [eFinancialModels](https://www.efinancialmodels.com/downloads/dcf-valuation-model) | 7 | 2,594 | 1,025 | Biggest stress test; uses CELL and TODAY |
| `7_lbo_model_1_0.xlsx` | LBO (with 3 statements and DCF) | [Wall Street Oasis](https://www.wallstreetoasis.com/template/leveraged-buyout-lbo-model-template) | 14 | 2,306 | 589 | The most sheets; uses XIRR |
| `Free-Three-Statement-Financial-Model-V2.7-Excel-Version.xlsx` | Three-statement model | [eFinancialModels](https://www.efinancialmodels.com/downloads/three-statement-model/) | 6 | 1,667 | 545 | Third large linked model |
| `CFI-Case-Study-Three-Statement-Model.xlsx` | Three-statement model (one sheet) | [CFI](https://corporatefinanceinstitute.com/resources/financial-modeling/case-study-3-statement-model-template/) | 2 | 515 | 0 | Long rows on a single sheet |
| `CFI-Retail-Industry-Comps-Template.xlsx` | Comparable companies | CFI | 2 | 111 | 0 | Repeated row formulas, for pattern checks |
| `CFI-DCF-Model-Template-Updated.xlsx` | DCF (small) | [CFI](https://corporatefinanceinstitute.com/resources/templates/excel-models/dcf-model-template/) | 2 | 69 | 0 | Date and finance functions: XNPV, XIRR, YEARFRAC |
| `CFI-EBITDA-Template.xlsx` | EBITDA calculation | CFI | 2 | 14 | 0 | Sanity test |
