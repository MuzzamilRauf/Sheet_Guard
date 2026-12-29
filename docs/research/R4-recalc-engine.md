# R4: Spreadsheet recalculation engine

**Owner:** Muhammad Muzzamil Rauf · **Date:** 2026-12-28 · **Status:** Done

## Question
Can a Python library recalculate real Excel financial models correctly, fast enough and within the memory of our free host, both as saved and after one input changes?

## Why it matters
Two of SheetGuard's core features depend on recalculation:
- **Impact** (node 6, Judge): change a suspect cell, recalculate, and measure how far the outputs move.
- **Fix verification** (node 8, Verifier): apply a suggested fix to a copy, recalculate, and check that nothing else breaks.

If recalculation is wrong or too slow, both features fail.

## Test set
Seven free templates in `workbooks/` (not committed, see [workbooks/README.md](../../workbooks/README.md)):

| Workbook | Sheets | Formulas | Links between sheets |
|---|---|---|---|
| eFinancialModels DCF V4.5 | 7 | 2,594 | 1,025 |
| Wall Street Oasis LBO | 14 | 2,306 | 589 |
| eFinancialModels 3-Statement V2.7 | 6 | 1,667 | 545 |
| CFI 3-Statement Case Study | 2 | 515 | 0 |
| CFI Retail Industry Comps | 2 | 111 | 0 |
| CFI DCF | 2 | 69 | 0 |
| CFI EBITDA | 2 | 14 | 0 |
| **Total** | | **7,276** | **2,159** |

They use about 30 Excel functions, including XNPV, XIRR, YEARFRAC, CHOOSE, INDEX/MATCH, IFERROR, and the volatile TODAY() and CELL(). The LBO contains 3 Excel Data Tables.

## Tests run
Scripts are in `scratch/r4/` (git-ignored research code). Versions: Python 3.14.4, `formulas` 1.3.4, `pycel` 1.0b30, `openpyxl` 3.1.5, LibreOffice 26.2.7.

1. **Accuracy vs Excel** (`recalc_test.py`): recalculate every formula and compare with the value Excel saved in the file. Dates count as equal to their serial numbers, the tolerance is 1e-6, and cells that depend on TODAY()/CELL() are excluded, because they change on every run.
2. **Render limits** (`run_render_sim.sh`): the same test in Docker with 0.1 CPU, 512 MB and no swap.
3. **Partial recalculation** (`partial_recalc_test.py`): change one input and compare (A) a full recalculation, (B) recalculating only the affected cells, and (C) a compiled function from input to outputs.
4. **Correctness after a change** (`libreoffice_check.py`): raise an input by 10%, recalculate the copy in headless LibreOffice, and compare every formula with `formulas`.

## Findings

### 1. `formulas` matches Excel exactly; `pycel` does not

| Workbook | `formulas` match (Py 3.14) | `pycel` match (Py 3.12) | Cells skipped (TODAY/CELL) |
|---|---|---|---|
| eFM DCF | **100%** | 50.5% | 763 |
| WSO LBO | **100%** | 99.7% | 0 |
| eFM 3-Statement | **100%** | 52.7% | 22 |
| CFI 3-Statement | **100%** | 100% | 0 |
| CFI Retail Comps | **100%** | 88.3% | 0 |
| CFI DCF | **100%** | 87.0% | 0 |
| CFI EBITDA | **100%** | 100% | 0 |

- `pycel` **does not run on Python 3.14**. It fails on simple formulas like `=D4-D5` because it uses `ast` features that 3.14 removed. On 3.12 it is less accurate and used **1.8 GB** on the eFM DCF.
- `formulas` **cannot load Excel Data Tables** (`DataTableFormula`). Replacing the 3 Data Table cells in the LBO with their saved values fixed it.

### 2. `formulas` stays correct after an input changes
After raising an input by 10% (14 inputs across the 7 files), `formulas` matched LibreOffice on **100% of all formula cells and 100% of the affected cells**. LibreOffice itself matched Excel 100% on the unchanged files, so it is a trustworthy reference.

### 3. Memory fits; speed on Render's free tier does not

| Workbook | Laptop: load / full recalc | Render-like (0.1 CPU): load / full recalc | Peak memory |
|---|---|---|---|
| WSO LBO | 10.7 s / 1.2 s | **374.5 s / 47.4 s** | 314–326 MB |
| eFM DCF | 7.9 s / 1.2 s | 278.2 s / 38.3 s | 239–249 MB |
| eFM 3-Statement | 5.2 s / 0.9 s | 187.0 s / 26.7 s | 201–203 MB |
| CFI 3-Statement | 3.1 s / 0.2 s | 116.6 s / 10.5 s | 167–171 MB |
| CFI EBITDA | 0.9 s / 0.01 s | 39.4 s / 1.0 s | 116 MB |

- Memory stays under Render's 512 MB on every file, peaking at about 390 MB in the partial-recalculation test.
- Render-like limits are about **35–40× slower** than the laptop.

### 4. Recalculating only the affected cells helps, but does not remove the gap (laptop)

| Workbook | Full (A) | Affected cells only (B) | Compiled call (C) | Compile, once |
|---|---|---|---|---|
| WSO LBO | 1.14 s | 0.38 s (3×) | 0.046 s (25×) | 0.25 s |
| eFM DCF | 1.03 s | 0.68 s (1.5×) | 0.45 s (2.3×) | 1.46 s |
| eFM 3-Statement | 0.74 s | 0.46 s (1.6×) | 0.17 s (4×) | 0.75 s |
| CFI 3-Statement | 0.21 s | 0.03 s (7×) | 0.004 s (50×) | 0.14 s |

B and C gave exactly the same values as A, and the list of affected cells from our dependency tracing was complete (0 cells missed).

**Estimate for one LBO audit on Render with 20 findings:** load 6 min + 20 × about 15 s = **about 11 minutes**. A full recalculation per finding would take about 22 minutes.

### 5. Saving with openpyxl drops some workbook features
Saving the eFM DCF with openpyxl removed its **Data Validation and Sparklines** (openpyxl warning: "extension is not supported and will be removed"). Writing the corrected workbook this way could damage the user's file.

## Options
| Option | For | Against |
|---|---|---|
| `formulas` | 100% accurate on all 7 models, also after changes; runs on Python 3.14; under 512 MB; supports partial recalculation and compiled functions | Slow to load on 0.1 CPU; no Data Tables |
| `pycel` | Fast to load | Broken on 3.14; 50–53% accuracy on the two largest models; 1.8 GB peak |
| LibreOffice headless as the engine | Very accurate, supports Data Tables | Heavy process, slow, hard to fit in 512 MB with the API |

## Decision
1. **Engine:** use **`formulas`** on **Python 3.14**. Drop `pycel`.
2. **Recalculation strategy:** load each workbook **once** per audit and keep the model in memory for the whole audit.
   - **Impact (node 6):** recalculate only the cells affected by each finding (method B).
   - **Verifier retries (node 8):** compile the input-to-outputs function once per finding and call it for each retry (method C).
3. **Data Tables:** replace them with their saved values before loading, and tell the user in the report that Data Table cells were not recalculated.
4. **Volatile cells:** detect TODAY(), NOW(), RAND(), CELL(), INFO(), OFFSET() and INDIRECT(), and their dependents. Exclude them from impact and verification, and list them in the report.
5. **Writing the corrected workbook:** do **not** re-save the whole workbook with openpyxl. Design a writer that changes only the fixed cells and keeps every other part of the file. This goes to Phase 2 (design).
6. **Host:** Render's free tier is accurate enough and fits in memory, but it is slow. See [R9](R9-free-tiers.md) for the hosting decision and limits.

## Open items
- Maximum file size and maximum findings per audit: set these in Phase 2 (design), based on the Render timings above.
- Re-test with formulas outside our 30 functions (e.g. XLOOKUP, dynamic arrays) when the R6 benchmark set is built.

## Sources
- [formulas on PyPI](https://pypi.org/project/formulas/)
- [pycel on PyPI](https://pypi.org/project/pycel/)
- [openpyxl documentation](https://openpyxl.readthedocs.io/)
- Raw results: `scratch/r4/results/*.json` (local, git-ignored)
