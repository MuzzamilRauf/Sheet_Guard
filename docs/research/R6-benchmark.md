# R6: Benchmark dataset

**Owner:** Muhammad Muzzamil Rauf · **Date:** 2026-12-28 · **Status:** Done

## Question
How do we measure whether SheetGuard finds spreadsheet errors, and how often it raises false alarms, in a way that is repeatable and runs in CI?

## Why it matters
Without a benchmark, "SheetGuard finds errors" is a claim nobody can check. The benchmark score is also the gate in CI: a change that makes detection worse fails the build.

## Findings

### 1. There is no standard public benchmark
A 2014 workshop review found **no public data set for spreadsheet fault localization**. Researchers build their own, usually by taking a corpus such as EUSES and injecting faults with mutation operators. ([SEMS 2014](https://spreadsheets.sai.tugraz.at/wp-content/uploads/sites/3/2015/06/2014_07_SEMS_benchmarks.pdf))

### 2. Datasets we can use

| Dataset | What it is | Errors labelled? | Use for us |
|---|---|---|---|
| **Our 7 financial models** ([workbooks/](../../workbooks/README.md)) | DCF, LBO and 3-statement models, 7,276 formulas | No, so we inject them | **Main set:** matches our target users |
| **Modified EUSES** (TU Graz) | 576 versions of EUSES spreadsheets, **each with one injected fault**; a second set has 2 or 3 faults | Yes (injected) | Comparison with published research |
| **Enron Error Corpus** (Schmitz & Jannach, 2016) | **36 real errors** found in Enron spreadsheets by tracing file versions and emails; each has the faulty and the corrected file, the cell range and the error type | Yes (real) | **Realism check:** do we catch errors people actually made? |
| ExceLint suite (Barowy et al.) | 70 spreadsheets with annotated formula errors, from the CUSTODES/EUSES corpora | Yes | Baseline numbers to compare against |
| Enron corpus (Hermans & Murphy-Hill, 2015) | Over 15,000 real business spreadsheets; 24% of those with formulas contain an Excel error value | No | Extra clean models; false-alarm tests |
| FUSE | 249,376 unique spreadsheets from the web | No | Not needed for now |

### 3. How to inject errors
Abraham & Erwig (2009) define **mutation operators for spreadsheets**, based on errors reported in the literature, and intended for "seeding spreadsheets with errors" to evaluate detection tools. We adapt them to our MVP error types (final list in R2):

| Our error type | Mutation | Example |
|---|---|---|
| Wrong reference | Shift one reference by a row or a column | `=D12*E5` → `=D12*E6` |
| Range off by one | Shrink or grow a range by one cell | `=SUM(B5:B20)` → `=SUM(B5:B19)` |
| Hard-coded number | Replace a formula with its current value | `=B5*1.1` → `110` |
| Reference to an empty cell | Point a reference at a blank cell | `=C7` → `=C70` |
| Missing `$` (absolute reference) | Make an absolute reference relative | `=$B$2*C5` → `=B2*C5` |
| Wrong operator | Change `+` to `-`, or `*` to `/` | `=B5+B6` → `=B5-B6` |
| Deleted formula (added after the Enron check, finding 6) | Clear a formula cell | `=SUM(H19:H20)` → empty |
| Circular reference (R2) | Extend a total to include itself, or point a reference at a cell that uses this one | `=SUM(B5:B20)` in B21 → `=SUM(B5:B21)` |
| Broken link (R2) | Replace a reference with `#REF!`, as Excel does when the cell is deleted | `=YEAR(G19)` → `=YEAR(#REF!)` |

The final list of 9 types was decided in [R2](R2-error-taxonomy.md).

A lesson from the same authors: about **47% of seeded faults were not detectable** when only one set of input values was used. So each injected error must be checked for whether it changes any value at all.

### 4. How published tools score
ExceLint, on its 70-spreadsheet suite: **mean adjusted precision 63.7%** and **recall 62.1%**, against 19.6% precision for CUSTODES. "Adjusted precision" counts a tool as correct (precision 1) when it flags nothing in a workbook that has no errors. ([ExceLint paper](https://arxiv.org/pdf/1901.11100))

These are useful reference points: a first version of SheetGuard's code detectors should aim to be in the same range on similar data.

### 5. What the downloaded datasets contain (checked 2026-12-28)
Downloaded to `workbooks/benchmark/` (git-ignored). No licence is stated; both pages ask users to **cite the original paper** (Hofer et al. 2013 for EUSES, Schmitz & Jannach 2016 for Enron).

| Dataset | Answer keys | Faulty cells | Spreadsheets | Notes |
|---|---|---|---|---|
| Modified EUSES, single fault (`euses-single/`, 54 MB zip) | 705 | 705 (one each) | `.xls` | **109 in the "financial" domain**; others: homework 298, modeling 83, database 77, inventory 71, grades 39 |
| Modified EUSES, 2–3 faults (`euses-multi/`, 7 MB zip) | 217 | 529 | `.xls` | 25 financial |
| Enron Error Corpus (`enron-errors/`, 0.8 MB zip) | 26 | 630 | 26 `.xls`, 1 `.xlsx` | Real errors; the fault type is **blank** in every key |

- **Format problem:** 2,439 of the 2,442 files are **`.xls`** (Excel 97–2003). `formulas` and `openpyxl` read only `.xlsx`, so the files must be converted first (headless LibreOffice can do it, see R4).
- **Answer keys** are text files: `FAULTY_CELLS_n=sheet!column!row` (sheet numbered from 0), `FAULT_TYPE_n`, plus correct and incorrect output cells with expected values. Easy to parse.
- **Fault types in EUSES** use Abraham & Erwig's operator codes:

| Code | Count (single) | Meaning | Our error type |
|---|---|---|---|
| AOR | 140 | Arithmetic operator replacement (`+` → `-`) | Wrong operator |
| CRR | 133 | Replaces a constant in a formula with a reference *(name not confirmed)* | Wrong reference |
| FRC | 107 | Overwrites a formula with a constant | **Hard-coded number** |
| FFR | 95 | Formula function replacement (`SUM` → `AVERAGE`) | Wrong function |
| CRP | 81 | Constant replacement in a formula *(name not confirmed)* | Wrong constant |
| CRS | 69 | Contiguous range shrinking | **Range off by one** |
| RFR | 61 | Changes a reference to a neighbouring cell | **Wrong reference** |
| ROR | 19 | Relational operator replacement (`>` → `>=`) | Wrong operator |

The full operator table in the paper is an image and could not be read as text; the two names marked "not confirmed" should be checked in the paper.

### 6. Can `formulas` read these datasets? (tested 2026-12-29)
Script: `scratch/r6/convert_and_check.py`. It converts each `.xls` to `.xlsx` with headless LibreOffice (default "never recalculate", so Excel's saved values are kept), then runs the R4 accuracy test on every file.

| Group | Files | Loaded | 100% match | Below 99% | Crashed |
|---|---|---|---|---|---|
| Enron (real errors) | 26 | 25 | 21 | 3 | 1 |
| EUSES financial, originals | 32 | 29 | 25 | 4 | 3 |
| EUSES financial, faulty versions | 109 | 102 | 90 | 12 | 7 |
| **Total** | **167** | **156 (93%)** | **136** | **19** | **11** |

**Why files crashed (11):**
- **3D references** such as `=SUM('1003:1856'!D6)` (a sum across a range of sheets): not supported by `formulas`.
- A range that ends at a **defined name** (`=Deals!$C$2:EndofDPoint`): not supported.
- An old-style Excel **Data Table** (`TABLE`): not supported, same as in R4.
- Files that `openpyxl` could not read after conversion.
- A first run also crashed on **file names containing `%`**, because `formulas` uses the file name in a `%`-format string. Renaming files to safe names fixed all of these (23 files).

**Why 19 files matched less than 99%, none of them a calculation error in `formulas`:**
- **10 files (the `hist…` family): saved values are rounded**, e.g. Excel saved 0.419 and `formulas` computed 0.41887. The workbook stores values as displayed ("precision as displayed").
- **3 Enron files: links to other workbooks**, e.g. `=[1]May!$J$10`. The linked files are not in the corpus, so `formulas` returns `#REF!`; Excel had saved the last known value.
- **6 files (the `my_financial_model` family): unclear.** Excel saved `0` for `=Depreciation!L7`, and `formulas` computes 142,857. The saved values may be out of date (for example, Excel set to manual calculation). Not yet confirmed.

**Answer keys:**
- EUSES: 107 of 109 faulty cells found in the converted files (2 could not be checked because those files failed to open).
- Enron: 481 of 630 faulty cells hold a formula; the other **149 are empty**. These are errors of omission, where a formula is missing. SheetGuard needs a way to flag "a formula should be here".

**What this means for SheetGuard:**
1. **External links** to other workbooks are common in real files (3 of 26 Enron files). SheetGuard should treat them as fixed inputs that use the saved value, and say so in the report.
2. **"Precision as displayed"** files should be detected, and comparisons should allow for the rounding, or saved and recalculated values will look like errors.
3. 3D references and defined-name ranges are rare in our data, but `formulas` cannot load files that contain them, so SheetGuard must report "not supported" clearly instead of failing.

### 7. Injected errors in our 7 models (tested 2026-12-29)
Script: `scratch/r6/inject_errors.py` (seed 42). Per workbook: 1 clean copy and 10 copies with 3–5 errors each, written to `workbooks/benchmark/injected/` (git-ignored) with one answer key, `answer_key.json`. Types are dealt in turn, and each is placed in a cell it fits, so the counts are balanced. Each copy was then recalculated with `formulas` and compared with the clean copy.

| Error type | Planted | Visible | Silent |
|---|---|---|---|
| Wrong reference | 35 | 30 | 5 |
| Range off by one | 32 | 22 | 10 |
| Hard-coded number | 33 | 0 | 33 |
| Reference to an empty cell | 33 | 30 | 3 |
| Missing `$` | 21 | 0 | 21 |
| Wrong operator | 36 | 34 | 2 |
| Deleted formula | 34 | 28 | 6 |
| Circular reference | 36 | 34 | 2 |
| Broken link | 34 | 33 | 1 |
| **Total** | **294** | **211 (72%)** | **83 (28%)** |

- **No crashes:** all 77 copies (70 with errors, 7 clean) loaded and recalculated, including the circular ones.
- **Silent errors are expected for 2 types:** a hard-coded number keeps today's value, and a missing `$` changes nothing until the formula is copied. Only checks on the formulas themselves (not on values) can find these.
- **The other 29 silent errors** changed a formula but not its value, for example a reference moved to a cell holding the same number. This matches Abraham & Erwig's warning (finding 3).
- **Missing `$` has fewer errors (21)**, because some workbooks have no absolute references to remove.
- An earlier run, before the types were balanced and before R2 added circular references and broken links, planted only 9–10 errors of some types.
- Saving copies with `openpyxl` dropped Data Validation and Sparklines (warnings in the run), as known from R4. This does not affect formulas or values.

## Proposed design (confirmed by findings 6 and 7)

1. **Three layers:**
   - **Injected errors in our 7 financial models:** the main score, and the one CI enforces.
   - **Modified EUSES:** compare with published research.
   - **Enron Error Corpus (36 real errors):** a realism check, reported but not enforced in CI.
2. **Injection script:** copy each workbook and inject **3–5 errors per copy**, about 10 copies per workbook, with a fixed random seed so every run is identical. It saves an **answer key** per copy (JSON): sheet, cell, error type, original formula, injected formula.
3. **Impact label:** use `formulas` (R4) to recalculate each copy and mark every injected error as **visible** (changes at least one value) or **silent** (changes nothing). Report both; silent errors only count against code detectors that look at formulas, not values.
4. **Clean baseline:** run SheetGuard on the unchanged workbooks too. Anything it flags there is a **false alarm**, unless we check by hand that it is a real error in the original.
5. **Scores, per error type and overall:**
   - **Recall** = injected errors found ÷ injected errors
   - **Precision** = correct findings ÷ all findings (and adjusted precision, as ExceLint defines it)
   - **False alarms per clean workbook**
6. **CI rule:** the build fails if overall recall or precision drops by more than 2 points from the last accepted score.
7. **Storage:** workbooks and copies stay git-ignored (licences). The repo keeps the injection script, the random seed and the answer keys, so anyone can rebuild the benchmark from the same downloads.

## Decision
1. **Use the proposed design above**, now tested:
   - **Main score (CI):** the 7 financial models with 294 injected errors of the 9 MVP types (R2), plus 7 clean copies for false alarms.
   - **Comparison:** the 156 EUSES and Enron files that `formulas` can load.
   - **Realism check:** Enron's real errors; reported, not enforced in CI.
2. **Score visible and silent errors separately.** Value checks can only find the 211 visible errors; the 83 silent ones need formula checks.
3. **Target for the first version:** recall and adjusted precision of about **60%**, the same range as ExceLint (finding 4).
4. **CI rule:** the build fails if overall recall or precision drops by more than 2 points from the last accepted score.
5. **In Phase 3,** the injection script moves from `scratch/r6/` into the repo (for example `backend/benchmark/`), with the seed and the answer key. The workbooks and copies stay git-ignored.
6. **SheetGuard requirements found here:** treat external links as fixed inputs, detect "precision as displayed", and report unsupported features (3D references, defined-name ranges) clearly instead of crashing.

## Open items (do not block the decision)
- Find the cause of the `my_financial_model` mismatches (probably out-of-date saved values; recalculate in LibreOffice to confirm).
- Check the ExceLint GitHub repository for its benchmark files (R3).
- Confirm the names of CRR and CRP in the Abraham & Erwig paper (Table 3).

## Sources
- Hofer, Riboira, Wotawa, Abreu, Getzner: "On the Empirical Evaluation of Fault Localization Techniques for Spreadsheets", FASE 2013 (citation requested for Modified EUSES)
- [SEMS 2014: Spreadsheet benchmarks](https://spreadsheets.sai.tugraz.at/wp-content/uploads/sites/3/2015/06/2014_07_SEMS_benchmarks.pdf)
- [Modified EUSES corpus (TU Graz)](https://spreadsheets.sai.tugraz.at/index.php/corpora-for-benchmarking/euses)
- [Enron Error Corpus (TU Graz page)](https://spreadsheets.sai.tugraz.at/?p=343)
- [Enron error list (TU Dortmund)](https://ls13-www.cs.tu-dortmund.de/homepage/spreadsheets/enron-errors-files/sheet001.htm)
- [Schmitz & Jannach, VL/HCC 2016](https://web-ainf.aau.at/pub/jannach/files/Conference_VL_HCC_2016.pdf)
- [Hermans & Murphy-Hill: Enron's Spreadsheets and Related Emails](https://arxiv.org/pdf/1503.04055)
- [ExceLint paper (arXiv 1901.11100)](https://arxiv.org/pdf/1901.11100)
- [ExceLint on GitHub](https://github.com/ExceLint/ExceLint)
- [Abraham & Erwig: Mutation Operators for Spreadsheets (TSE 2009)](https://web.engr.oregonstate.edu/~erwig/papers/MutationOps_TSE09.pdf)
- [Abraham & Erwig: Test-driven goal-directed debugging (VL/HCC 2008)](https://web.engr.oregonstate.edu/~erwig/papers/TestDrivenDebugging_VLHCC08.pdf)
