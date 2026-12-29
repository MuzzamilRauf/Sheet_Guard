# R2: Error taxonomy and MVP scope

**Owner:** Muhammad Muzzamil Rauf · **Date:** 2026-12-29 · **Status:** Done

## Question
What kinds of errors appear in spreadsheets, how can each be detected, and which ones does the MVP cover?

## Why it matters
The error types decide which detectors we build (code or LLM), what the benchmark plants (R6), and what the audit report can promise.

## Findings

### 1. The two standard taxonomies
**Panko & Halverson (1996), revisited by Panko (2008):**
- **Quantitative** errors make a bottom-line value wrong; **qualitative** errors do not, but make errors more likely later.
- Quantitative errors are of three types:
  - **Mechanical:** typing and pointing errors, "simple slips"
  - **Logic:** the wrong algorithm, or the wrong formula for it (split into pure logic and domain logic, such as accounting mistakes)
  - **Omission:** things left out that should be there; "especially dangerous because they have low error rates", so people rarely notice them
- "The most common qualitative error is putting a number into a formula instead of a cell reference": a **latent** error that causes mistakes later, in what-if analysis.
- An error is counted **once, in the cell where it occurs**, even if it spreads to copied or dependent cells. We use the same rule in the benchmark.

**Rajalingham, Chadwick & Knight (2000):**
- **System-generated** errors (the software) vs **user-generated** errors.
- User-generated **quantitative** errors:
  - **Accidental:** omission, alteration or duplication, by the developer, the data inputter or the person reading the output
  - **Reasoning:** domain knowledge (real-world knowledge, mathematical representation), or implementation (syntax, logic)
- User-generated **qualitative** errors:
  - **Semantic:** structural (layout, wrong or unclear headings, assumptions not reflected in the model) or temporal
  - **Maintainability**

### 2. Full list of error types
"Code" means a rule over the formulas and the dependency graph; "LLM" means it needs to understand labels and meaning.

| # | Error type | Example | Taxonomy | Detected by | MVP |
|---|---|---|---|---|---|
| 1 | Wrong reference | `=C9*D8` should be `=C10*D8` | Mechanical | Code: breaks the pattern of its row | **Yes** |
| 2 | Range off by one (wrong SUM range) | `=SUM(B5:B19)` misses B20 | Mechanical | Code: range shorter than its block or its neighbours' ranges | **Yes** |
| 3 | Hard-coded number | `=B5*1.1`, or `110` in a row of formulas | Qualitative (latent) | Code: a constant inside a formula row or inside a formula | **Yes** |
| 4 | Reference to an empty cell | `=C70` where C70 is blank | Mechanical / omission | Code | **Yes** |
| 5 | Missing `$` | `=B2*C5` should be `=$B$2*C5` | Mechanical / implementation | Code: compare with copied neighbours | **Yes** |
| 6 | Wrong operator | `=H5-H6-H7` should be `=H5+H6-H7` | Mechanical or logic | Code (pattern break), LLM for intent | **Yes** |
| 7 | Deleted (missing) formula | an empty cell in a row of formulas | Omission | Code: a gap in a formula block | **Yes** |
| 8 | Circular reference | `B21 =SUM(B5:B21)` | Implementation | Code: a cycle in the graph | **Yes** |
| 9 | Broken link | `=#REF!+B5`, or a link to a missing workbook | System / omission | Code | **Yes** |
| 10 | Error values (`#DIV/0!`, `#N/A`) | `=B5/B6` where B6 is 0 | Implementation | Code | Later (easy) |
| 11 | Wrong function | `=AVERAGE(...)` should be `=SUM(...)` | Logic | Code (pattern), LLM | Later |
| 12 | Wrong constant | a tax rate of 0.35 instead of 0.25 | Domain knowledge | LLM | Later |
| 13 | Double counting | a subtotal included in a total | Duplication | Code and LLM | Later |
| 14 | Sign error | expenses added to revenue | Logic | LLM | Later |
| 15 | Wrong units or scale | thousands mixed with millions | Domain knowledge | LLM | Later |
| 16 | Model logic (balance sheet does not balance) | assets ≠ liabilities + equity | Domain knowledge | Code check and LLM | Later |
| 17 | Wrong period | 2025 revenue uses the 2024 growth rate | Mechanical / logic | Code (pattern), LLM | Later |
| 18 | Lookup errors | `VLOOKUP` with approximate match | Implementation | Code | Later |
| 19 | Wrong or unclear labels | heading says "Net" but the formula is gross | Semantic (structural) | LLM | Later |
| 20 | Duplicate input rows | the same data entered twice | Duplication (data inputter) | Code | Later |
| 21 | Stale saved values | manual calculation mode (seen in R6) | System-generated | Code | Later |
| 22 | Hidden content, unused inputs, fragile functions (`OFFSET`, `INDIRECT`) | | Maintainability | Code | Later |

**Pattern break** (suggested in the plan) is a **detection method**, not an error type: it finds types 1, 5, 6, 7, 11 and 17, by comparing a formula with its neighbours. This is how ExceLint works (R3).

## Decision
1. **The MVP covers 9 error types, all detected by code:**
   1. wrong reference
   2. range off by one
   3. hard-coded number
   4. reference to an empty cell
   5. missing `$`
   6. wrong operator
   7. deleted formula
   8. circular reference
   9. broken link
2. **The R6 benchmark plants exactly these 9 types**, in about equal numbers.
3. **The LLM's job in the MVP** is to explain each finding and judge whether it matters (for example, whether a hard-coded number is a known assumption). It is not a separate detector yet.
4. **Later versions** add types 10–22. Error values (10) come first, because it is the easiest.
5. **Counting rule:** one error per cell where it occurs, as Panko & Halverson do.

## Sources
- [Rajalingham, Chadwick, Knight: Classification of Spreadsheet Errors (EuSpRIG 2000, arXiv 0805.4224)](https://arxiv.org/abs/0805.4224)
- [Panko: Revisiting the Panko–Halverson Taxonomy of Spreadsheet Errors (EuSpRIG 2008, arXiv 0809.3613)](https://arxiv.org/abs/0809.3613)
- Panko & Aurigemma: Revising the Panko–Halverson taxonomy of spreadsheet errors, Decision Support Systems 49 (2010), DOI 10.1016/j.dss.2010.02.009
- [Abraham & Erwig: Mutation Operators for Spreadsheets (TSE 2009)](https://web.engr.oregonstate.edu/~erwig/papers/MutationOps_TSE09.pdf)
- [ExceLint paper (arXiv 1901.11100)](https://arxiv.org/pdf/1901.11100)
- R6 findings 6 and 7 (Enron missing formulas, stale values, external links): [R6-benchmark.md](R6-benchmark.md)
