# R3: Prior art on detection methods

**Owner:** Muhammad Muzzamil Rauf · **Date:** 2026-12-29 · **Status:** Done

## Question
How do existing tools find spreadsheet errors, and which detection method should SheetGuard use for each of the 9 MVP error types (R2)?

## Why it matters
The detection rules are SheetGuard's code detectors (node 3). The LLM judge (node 4) gets their findings. If the rules raise too many false alarms, users stop trusting the tool, and every false alarm also costs an LLM call.

## Findings

### 1. What existing tools do
| Tool | Method | Reported result |
|---|---|---|
| **ExceLint** (Barowy, Berger, Zorn; OOPSLA 2018) | Turns each formula into **reference vectors**: arrows from the cell to each input, stored as offsets (Δx, Δy, Δsheet). Copied formulas get the same **fingerprint**. It splits each sheet into rectangles of equal fingerprints (by minimising entropy) and flags the cells whose "fix" would make the layout simplest. | Mean precision 64.1%, recall 62.1% (median 100% for both), on 70 annotated spreadsheets; median 5 s per spreadsheet. Flags nothing on clean workbooks. |
| **CUSTODES** (Cheung et al.; ICSE 2016) | Groups cells by formula and layout features, then flags the cells that don't fit their group ("smells") | On ExceLint's annotations: mean precision 20.3%, recall 61.2% |
| **AmCheck** (Dou, Cheung, Wei; ICSE 2014) | Finds **cell arrays** (rows or columns that should share one formula) whose cells compute different things, then infers the intended formula to repair them | Cell arrays are common: 16,385 in 993 of 4,037 EUSES spreadsheets. Its follow-up, CACheck (2017), reports 86.8% precision and 71.0% recall, against AmCheck's 71.9% and 60.3%. |
| **Hermans et al.** (ICSE / ICSM 2012, EMSE 2015) | **Smells** adapted from Fowler's code smells: complex formulas, long calculation chains, too many links between sheets | Smells are common and sometimes reveal real errors, but they flag **design weaknesses**, not errors |
| **Excel's built-in error checking** | Fixed rules, including "inconsistent with formulas in the region", "omits cells in a region" and "refers to empty cells" | Only marks a cell. It doesn't measure the impact or suggest a fix, and Microsoft notes that a flag "does not always mean that the formula is wrong". |

### 2. Lessons we reuse
1. **R1C1 form is the core idea.** A formula written as offsets (`=R[-1]C+R[-2]C`) is the same text in every copied cell, so comparing strings finds a broken pattern. This is a simple version of ExceLint's fingerprints.
2. **Totals look different from the cells they add up, but are usually right.** ExceLint skips aggregates next to their inputs (its "condition 3").
3. **When 2 groups disagree, a tool can't tell which is wrong.** ExceLint calls these **bug duals** and marks the smaller group as the error.
4. **Precision matters more than recall:** ExceLint says it "strongly favor[s] high precision over high recall", because users find low-precision tools untrustworthy.
5. ExceLint's code (BSD-2 licence) is an **archived Windows Excel add-in in F#**. We reuse the idea, not the code.

## Tests run
Script: `scratch/r3/detect_test.py` (git-ignored), on the R6 benchmark (294 errors in 70 copies, plus 7 clean copies). It only reads files and takes 16 s for all 77 copies. Each rule is scored separately.

**Rules tested:**
| Rule | What it flags |
|---|---|
| pattern_mid | A formula whose 2 neighbours (left and right, or above and below) match each other in R1C1 form, while it doesn't match any neighbour |
| pattern_end | The last cell of a row or column that differs from the 2 matching cells before it |
| gap | An empty cell or a typed number between 2 matching formulas, in a line that isn't blank |
| range_omits | `SUM`-style range that stops before numbers sitting between it and the formula, when those numbers aren't used elsewhere in the formula |
| range_short | A 1-row or 1-column range that stops one cell before the end of its data |
| empty_ref | A reference to an empty cell, when its neighbours with the same pattern point at filled cells, and the formula isn't guarded (`IFERROR`, `ISBLANK`) |
| broken_link | `#REF!`, or a link to another workbook |
| circular | A loop in the dependency graph (`networkx` strongly connected components) |

**Tuning that mattered (from looking at flags on the clean copies):**
- **Blank input rows in templates.** Many formulas point at rows the user fills in later. Flagging every one gave 129 false alarms on one model, so empty_ref now flags only the odd one out.
- **Blank spacer rows** between 2 similar formulas were flagged as gaps (107 on one model). Gaps now count only in lines that aren't blank.
- **Totals in a column of links** were flagged by pattern_mid. A cell that matches any neighbour is now skipped.
- These changes cut flags on the clean copies from **252 to 56**.

**Results per rule** (summed over 77 copies; "wrong" flags on clean models repeat in each of their 11 copies):
| Rule | Correct | Wrong | Tier |
|---|---|---|---|
| broken_link | 34 | 0 | Strong |
| circular | 35 | 0 | Strong |
| range_omits | 14 | 0 | Strong |
| pattern_mid | 102 | 63 | Strong |
| gap | 30 | 28 | Strong |
| empty_ref | 48 | 168 | Weak |
| range_short | 11 | 110 | Weak |
| pattern_end | 16 | 257 | Weak |

**Recall per error type (all rules):**
| Error type | Planted | Found | Recall |
|---|---|---|---|
| Wrong reference | 35 | 26 | 74% |
| Range off by one | 32 | 30 | 94% |
| Hard-coded number | 33 | 14 | 42% |
| Reference to an empty cell | 33 | 33 | 100% |
| Missing `$` | 21 | 11 | 52% |
| Wrong operator | 36 | 19 | 53% |
| Deleted formula | 34 | 16 | 47% |
| Circular reference | 36 | 34 | 94% |
| Broken link | 34 | 34 | 100% |
| **Total** | **294** | **217** | **74%** |

Recall is 81% on visible errors (171/211) and 55% on silent ones (46/83).

**The two tiers compared:**
| Rules | Recall | Mean adjusted precision | Flags on the 7 clean copies |
|---|---|---|---|
| **Strong only** | **60%** | **73%** | 10 |
| All rules | 74% | 48% | 56 |

The strong rules alone are on par with ExceLint (62% recall, 64% precision), with much simpler code.

**What the rules miss:** the lower-recall types (hard-coded number, wrong operator, deleted formula, missing `$`) are errors in **cells that aren't part of a pattern**, such as a one-off formula. No neighbour shows what the formula should be, so code can't find them by comparison.

**Known bug in the test:** the type guess for a pattern break diffs the A1 forms, so most wrong operators are labelled "wrong reference" (1 of 19 correct). The real detector should diff the R1C1 forms.

## Decision
1. **Detection method for each MVP type:**

   | Error type | Method |
   |---|---|
   | Wrong reference, missing `$`, wrong operator | R1C1 pattern break (pattern_mid strong, pattern_end weak), with the type taken from an R1C1 diff with the matching neighbour |
   | Range off by one | range_omits (strong), range_short (weak), and pattern break |
   | Hard-coded number, deleted formula | gap in a formula pattern (strong) |
   | Reference to an empty cell | empty_ref, odd one out only, skip guarded formulas (weak) |
   | Circular reference | cycle in the dependency graph (strong) |
   | Broken link | `#REF!` or an external-link check (strong) |

2. **Two confidence tiers.** Strong-rule findings go straight to the report. Weak-rule findings go to the **LLM judge (node 4)**, which keeps only the ones that look like real errors. The goal is the recall of all rules with the precision of the strong rules. R7 tests how well the LLM filters them.
3. **Write our own R1C1 detector** in Python on top of `openpyxl`'s tokenizer. Don't port ExceLint's entropy decomposition yet. Revisit it only if pattern-break recall is too low in Phase 3.
4. **Targets for the first version:** strong tier at about 60% recall and 70% precision (measured here), all tiers with the judge at 70% or more recall and 60% or more precision.
5. **Later, for one-off cells** (the main source of misses): the LLM reads labels and nearby formulas (a "Total" label with no `SUM`, a growth row with a different operator). This is beyond the MVP.

## Sources
- [Barowy, Berger, Zorn: ExceLint (OOPSLA 2018, arXiv 1901.11100)](https://arxiv.org/abs/1901.11100)
- [ExceLint on GitHub (archived, BSD-2)](https://github.com/ExceLint/ExceLint)
- [Cheung, Chen, Liu, Xu: CUSTODES (ICSE 2016)](https://yepangliu.github.io/files/ICSE2016.pdf)
- [Dou, Cheung, Wei: AmCheck (ICSE 2014)](https://wsdou.github.io/papers/2014-icse-amcheck.pdf)
- [Dou et al.: CACheck (TSE 2017)](https://wsdou.github.io/papers/2017-tse-cacheck.pdf)
- [Hermans, Pinzger, van Deursen: Detecting code smells in spreadsheet formulas (ICSM 2012)](https://research.tudelft.nl/en/publications/detecting-code-smells-in-spreadsheet-formulas)
- [Hermans, Pinzger, van Deursen: Detecting and visualizing inter-worksheet smells (ICSE 2012)](https://repository.tudelft.nl/record/uuid:3dec0b24-47c8-43ad-a8e4-be5fb2cc7e4d)
- [Hermans et al.: Detecting and refactoring code smells in spreadsheet formulas (EMSE 2015)](https://research.tudelft.nl/files/177577679/Hermans2015-smells.pdf)
- [Microsoft: Detect formula errors in Excel](https://support.microsoft.com/en-us/excel/detect-formula-errors-in-excel)
- [Microsoft: Fix an inconsistent formula](https://support.microsoft.com/excel/fix-an-inconsistent-formula)
