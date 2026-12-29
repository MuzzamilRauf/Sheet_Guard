# R5: How "impact" is measured

**Owner:** Muhammad Muzzamil Rauf · **Date:** 2026-12-29 · **Status:** Done

## Question
When SheetGuard finds an error, how do we measure how much it matters? That means three things:
- the **counterfactual:** the corrected version we recalculate with
- the **output cells:** which results we watch
- the **impact score**, and the levels of severity

## Why it matters
Impact decides the order of the report: the errors that move the valuation come first. It is also what makes SheetGuard different from a plain linter (R1): we don't just say "this cell looks odd", we say "fixing it changes Enterprise Value by 7%".

## Findings

### 1. How auditors decide what matters ("materiality")
- **ISA 320 sets no fixed percentage.** The auditor picks a benchmark and a percentage by judgement.
- **Common rules of thumb:** **5% of profit before tax** (a Maltese study found 5–10% in practice), **0.5–1% of revenue**, 1–2% of total assets.
- Auditors sort misstatements into 3 levels: **clearly trivial, consequential, material**. Guidance warns that an error is not harmless just because it falls below the threshold.
- **For SheetGuard:** impact **orders and labels** findings; it never hides one. In finance even a small error can matter, so every finding stays in the report.

### 2. Test: can code build the counterfactual? (Part A)
Script: `scratch/r5/impact_test.py` (git-ignored). For each of the 294 planted errors (R6), it builds the corrected formula with code rules only, without the answer key:
- **copy the pattern:** take the matching neighbour's formula and shift it to this cell, as Excel's fill does
- **extend the range** by one cell when it stops just before more data

It then compares the result with the true original formula.

| Error type | Planted | Exact | Wrong | No rule fits |
|---|---|---|---|---|
| Wrong reference | 35 | 24 | 1 | 10 |
| Range off by one | 32 | **30** | 0 | 2 |
| Hard-coded number | 33 | 27 | 2 | 4 |
| Reference to an empty cell | 33 | 21 | 4 | 8 |
| Missing `$` | 21 | 14 | 3 | 4 |
| Wrong operator | 36 | 24 | 2 | 10 |
| Deleted formula | 34 | 24 | 1 | 9 |
| Circular reference | 36 | 23 | 5 | 8 |
| Broken link | 34 | 25 | 0 | 9 |
| **Total** | **294** | **212 (72%)** | **18 (6%)** | **64 (22%)** |

- **Wrong counterfactuals** are mostly cells at the end of a row that are meant to differ, such as a last-year formula; the rule copies the row's pattern into them anyway.
- **"No rule fits"** means there is no pattern nearby. Those cases need the LLM's fix, which was 79% exact on the weak findings (R7).

### 3. Test: which cells are the outputs? (Part B)
- **Sinks:** numeric formula cells that no other formula uses.
- **Key outputs:** numeric formula cells whose row label names a key result: Enterprise Value, Equity Value, NPV, IRR, Net Income, Free Cash Flow, EBITDA, closing cash, total assets, and similar.

| Workbook | Formulas | Sinks | Key outputs | Key outputs that are sinks |
|---|---|---|---|---|
| LBO | 2,306 | 525 | 151 | 20 |
| CFI 3-statement case study | 515 | 115 | 20 | 0 |
| CFI DCF | 69 | 8 | 15 | 2 |
| CFI EBITDA | 14 | 3 | 4 | 3 |
| CFI retail comps | 111 | 52 | **0** | 0 |
| eFM DCF | 2,592 | 302 | 61 | 35 |
| eFM 3-statement | 1,666 | 344 | 70 | 31 |

- **"Cells nothing depends on" are not the outputs.** There are hundreds of them (checks, memo lines, last columns), and most key results are *not* among them, because summary sheets and charts use the key results.
- **Labels find the key outputs** in 6 of 7 models. The retail comps template has no matching labels, so **the user must be able to choose the outputs**.

### 4. Test: how large is the impact of a real error? (Part B)
Each planted error was applied **alone** to the clean copy, then the model was recalculated (294 recalculations, 704 s on the laptop, no crashes). The score is the largest % change of any key output.

| Error type | No change | < 0.1% | 0.1–1% | 1–5% | ≥ 5% | Output broken |
|---|---|---|---|---|---|---|
| Wrong reference | 17 | 0 | 2 | 2 | 12 | 2 |
| Range off by one | 19 | 0 | 0 | 3 | 9 | 1 |
| Hard-coded number | 33 | 0 | 0 | 0 | 0 | 0 |
| Reference to an empty cell | 16 | 0 | 0 | 3 | 12 | 2 |
| Missing `$` | 21 | 0 | 0 | 0 | 0 | 0 |
| Wrong operator | 27 | 0 | 0 | 1 | 7 | 1 |
| Deleted formula | 18 | 0 | 0 | 1 | 14 | 1 |
| Circular reference | 10 | 0 | 0 | 0 | 0 | 26 |
| Broken link | 18 | 0 | 0 | 0 | 0 | 16 |
| **Total** | **179** | **0** | **2** | **10** | **54** | **49** |

- **When an error reaches a key output, it is usually big:**
  - 54 change one by 5% or more, the usual audit materiality for profit
  - 49 break it (`#REF!`, or a loop)
  - only 2 are below 1%
- **179 change no key output.** 54 of these are silent (hard-coded numbers and missing `$`: same value today). The other 125 sit in parts of the model that the labelled outputs don't use. In total, 93 errors change some cells but no key output.
- **"No change today" is not "no risk":** a hard-coded number becomes wrong as soon as an input changes.

## Decision
1. **Counterfactual, in this order:**
   1. **Code rules** (copy the matching neighbour's pattern, extend the short range): exact 72% of the time on the benchmark.
   2. **Otherwise, the LLM's proposed fix** (R7).
   3. **Otherwise, "impact not measured"**, shown as such. Never shown as 0.

   Impact is always labelled **"estimated from the proposed fix"**, because a counterfactual can be wrong (6% here).
2. **Outputs:**
   - SheetGuard **proposes** key outputs from labels (the list above) and the user **confirms or edits** them before the audit
   - with no labelled outputs, it falls back to the formula cells that most other cells depend on
   - sinks alone are not used
3. **Impact score:** for each key output, relative change = |fixed − current| ÷ |current|. When the current value is 0, use the absolute change. The finding's impact is the **largest change over all key outputs**, with that output named ("Enterprise Value +7.2%"). We also show the number of cells that change.
4. **Severity levels:**

   | Level | Rule |
   |---|---|
   | **Critical** | A key output is broken (`#REF!`, a loop), or changes by **≥ 5%** |
   | **High** | A key output changes by **1–5%** |
   | **Medium** | A key output changes by less than 1% |
   | **Low** | No key output changes, but other cells do |
   | **Latent** | No value changes today (hard-coded number, missing `$`): a risk when inputs change |

   The 1% and 5% lines follow the audit rules of thumb (0.5–1% of revenue, 5% of profit). **Every level appears in the report**; the level sets only the order.
5. **Speed:** instead of reloading the workbook for each finding (this test: about 2.4 s per error), Phase 2 should compute the counterfactual cell's value and pass it as an **input override** to the partial recalculation from R4 (method B: 0.38 s for the LBO on the laptop).
6. **Later:** measure latent errors with a stress test (move the inputs by ±10% and see whether the hard-coded cell would then differ from its pattern).

## Sources
- [Materiality (auditing), Wikipedia](https://en.wikipedia.org/wiki/Materiality_(auditing))
- [ISA (UK) 320, Materiality in planning and performing an audit (FRC)](https://www.frc.org.uk/getattachment/163782e0-f168-4992-9cd3-c22dee7ce22f/ISA-(UK)-320_Revised-June-2016_Updated-May-2022.pdf)
- [ICAEW: Materiality in the audit of financial statements](https://icaew.com/-/media/corporate/files/technical/iaa/materiality-in-the-audit-of-financial-statements.ashx)
- [CPA Ireland: Materiality and its practicalities](https://www.cpaireland.ie/CPAIreland/media/Education-Training/Study%20Support%20Resources/P1%20Auditing/Relevant%20Articles/materiality-and-its-practicalities.pdf)
- [University of Malta: materiality study](https://www.um.edu.mt/library/oar/bitstream/123456789/139645/1/2518EMAACC597100014859_2.PDF)
- [Caseware: Define materiality ("clearly trivial" threshold)](https://www.caseware.com/docs/en/cloud/global-audit/define-materiality)
- R3 (detection), R4 (partial recalculation), R6 (benchmark), R7 (LLM fixes): [research notes](README.md)
