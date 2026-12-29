# R1: Problem, users and competitors

**Owner:** Muhammad Muzzamil Rauf · **Date:** 2026-12-30 · **Status:** Done

## Question
- Is the problem **real today** (2024–2026), not only in old famous cases?
- Who would use SheetGuard?
- What do the existing tools do? For each one: what it detects, whether it measures impact, whether it suggests fixes, and what it costs.
- What makes SheetGuard different, in one line?

## Why it matters
If spreadsheet errors were a solved, old problem, or if existing tools already measured impact and verified fixes, SheetGuard would have no reason to exist. The answer also sets the pitch, the README and what the MVP must prove.

## Findings

### 1. Recent incidents (2025–2026)
| When | Who | What went wrong | Damage | Could SheetGuard catch it? |
|---|---|---|---|---|
| **Sep 2026** | **Government of British Columbia, Canada** | 4 human errors in the gas-royalty forecast. The largest: **a formula dragged wrongly across a spreadsheet**. Others: a failed gas-unit conversion, and outdated prior-year data. | Gas revenue overstated by **C$1.46 billion** over 5 years. The deficit forecast rose by $450M, to a record **$13.8B**. The opposition called for an Auditor General review. | **Yes, the largest error:** a broken copied pattern is an MVP type (R2, R3). The unit and data errors are not formula errors. |
| **Early 2025** | **Canton of Thurgau, Switzerland** | A formula error in the Excel file behind the 2025–2028 building programme | Costs understated by **CHF 8.5 million**; found only after the budget debate | Likely (formula error) |
| **Made public Jul 2025** (the leak was in 2022) | **UK Ministry of Defence** | A spreadsheet sent by email contained **hidden data**: the details of about 19,000 Afghan relocation applicants | Relocation scheme **£400M so far** (up to about £850M), a compensation claim of about £1B, and £2.4M in legal fees for the court-ordered secrecy | No: a data-leak problem, not a calculation error (out of MVP scope) |
| 2025–2026 | Small US local governments (Onley VA, Sullivan ME, Mercer ND) | Formula errors in draft budgets | **$15,000 to $1.3 million**, found at review | Yes (formula errors) |

**Sources disagree on some figures.** The B.C. figure of C$1.46B is the government's own. The MoD cost figures differ between reports (£2B to £7B were quoted; the £400M is the Defence Secretary's figure to Parliament).

### 2. Recent research (2024–2026)
- **Thorne & Collins, "Anatomy of a Spreadsheet Failure"** (arXiv, Sep 2026):
  - classified **121 public spreadsheet incidents from 1995 to 2026** (the EuSpRIG horror-story archive) into 12 failure types
  - **formula, data-entry and data-handling errors account for 71 of the 121**; hidden or embedded data errors show the clearest rise
  - *(the 71/121 split comes from a summary of the paper; check it in the paper)*
- **EuSpRIG 2026 conference:** the theme was "Spreadsheets, AI Agents, Trust". Croll's "EuSpRIG at 25" paper describes the shift from cell errors to the risks of generative AI in spreadsheet work.
- **Poon, Lau, Yu & Tang, "Spreadsheet quality assurance: a literature review"** (*Frontiers of Computer Science*, 2024):
  - reviews 35.5 years of research
  - errors often start early, at problem definition and design
  - Press coverage headlined it as "94% of business spreadsheets have critical errors". **That figure comes from older studies the review cites, not from new tests**, so we do not present it as new data (see finding 6).

### 3. The new problem: AI now writes the formulas
- **Since late 2025 and through 2026**, AI assistants that build and edit Excel models have become widely available:
  - **Claude for Excel:** beta in October 2025, on all paid plans in May 2026
  - **ChatGPT for Excel:** May 2026
  - **Microsoft Copilot Agent Mode and finance features:** 2026

  Vendors report analysts using them to build and update models (vendor claims; we found no independent adoption figures).
- **The AI still makes errors:**

  | Evidence | Finding | Type of source |
  |---|---|---|
  | **FinSheet-Bench** (arXiv 2603.07316, Mar 2026) | The best model scored 82.4%: **about 1 error in every 6 questions** on financial spreadsheets. "No standalone model achieves error rates low enough for unsupervised use in professional finance." | Research preprint |
  | **MBABench-2.0** (arXiv 2610.31711, Oct 2026) | Agents building multi-year models make numerical mistakes, for example `NPV` with the wrong valuation date | Research preprint |
  | Practitioner tests (2026) | Claude and Copilot both built complete 5-year models with **material errors** that a trained modeller had to find; Copilot produced an unbalanced balance sheet it couldn't diagnose | Blog / guide |
  | Wall Street Prep tests (reported second-hand) | Every tool tested failed at the interest/cash circularity, and none modelled shares outstanding correctly | Secondary write-up; original not checked |

- **Why this matters for SheetGuard:**
  - More formulas are now written, faster, by tools that are wrong about 1 time in 6.
  - Humans review less of what they didn't write themselves.
  - So a **check by recalculation** (code, not another LLM opinion) matters more each year, not less.

### 4. Finance still runs on spreadsheets
- **AFP 2025 FP&A Benchmarking Survey** (362 respondents, run in autumn 2024): **96%** of FP&A professionals use spreadsheets for planning, and **93%** for reporting.
- **FP&A Trends Survey 2025** (459 finance professionals, sponsored by OneStream, a vendor):
  - **45%** still use spreadsheets as their *main* planning tool
  - in those teams, manual data collection and checking take about **50% of FP&A time**

### 5. Regulators now treat spreadsheets as models
- **UK PRA SS1/23, Model risk management principles for banks**, in force since **17 May 2024**: spreadsheets (end-user computing) that meet the definition of a model belong in the bank's model inventory and fall under model-risk controls.
- KPMG (March 2026) reports banks are still working to align with it.
- So in regulated finance, "checking the spreadsheet" is now expected work, not a nice-to-have.

### 6. Background: the famous older cases, and the "94%"
These are still often cited, but they are **background, not the main evidence**:

| Case | Year | Error | Damage |
|---|---|---|---|
| JPMorgan "London Whale" | 2012 | VaR spreadsheet with manual copy-paste; **divided by a sum instead of an average** | Part of a **$6.2 billion** trading loss |
| Reinhart–Rogoff | 2010 (found 2013) | The average **missed 5 of 20 countries** (a range that stops too early) | The headline result changed from −0.1% to +2.2% growth |
| TransAlta | 2003 | Cut-and-paste error in bid spreadsheet | **US$24 million** |
| Barclays / Lehman | 2008 | Hidden rows revealed when the sheet was reformatted | 179 unwanted contracts |
| Fannie Mae | 2003 | Spreadsheet error applying a new accounting rule | **$1.2 billion** misstatement |
| Public Health England | 2020 | Old `.xls` row limit | 15,841 COVID cases missed |

**The "94%" figure:**
- **Source:** Panko's review of **7 field audits since 1995, covering 88 spreadsheets**.
- **Limits:**
  - the sample is small, and not random
  - the studies used different definitions of "error"
  - older audits that counted only serious errors found **24% of 367** spreadsheets
- The 2024 Poon review repeats the figure from these older studies.
- **Wording to use:**
  > "In audits of real spreadsheets reviewed by Panko (7 studies, 88 spreadsheets), 94% contained at least one error. The sample is small and not random, but recent incident reviews (121 cases up to 2026) and 2026 AI benchmarks show the problem is current and growing."
- **Never write** "94% of all spreadsheets have errors".

### 7. Users
| User | Need | Why existing tools miss them |
|---|---|---|
| **Analysts** (banking, PE, FP&A), including those using AI to build models | Check a model, or an AI-built model, before it goes to a manager or client | Enterprise tools are bought by firms; add-ins need Windows Excel and an install |
| **Founders and small-company CFOs** | Trust a model before a fundraise or board meeting | Can't pay for a professional model audit; don't know which errors matter |
| **Students and learners** | Understand what is wrong and why | Paid tools are priced for professionals |
| **Reviewers and public-sector finance staff** (cases like B.C. and Thurgau) | A first pass that ranks errors by impact | Existing tools give long lists without numbers |

**MVP focus:** one person, one workbook, in the browser, free. No install, any operating system (R9).

### 8. Competitors (as listed in December 2026)
| Tool | What it is | What it detects | Measures impact? | Suggests fixes? | Price |
|---|---|---|---|---|---|
| **Macabacus** | Office add-in for finance | "Model Check": 50+ checks (formula errors, hard-codes, broken links, hidden data); formula consistency; tracing | **No** (not found) | **No** (not found) | Basic about $200/user/year (third-party); Professional, with the audit tools, about **$360/user/year**; Enterprise by quote |
| **CIMCON XLAudit** | Excel add-in for EUC risk and compliance | 60 criteria: errors, best practice (constants in formulas, VBA), inconsistencies (badly copied formulas); lineage; documentation | **No** | **No** | Not published (quote) |
| **PerfectXL** | Excel tools (Risk Finder, Explore, Compare) | Risks such as broken formula sequences and incomplete references; structure view; version comparison | **No** (not found) | **No** (not found) | Not clear; one listing says from **€69/month** per tool |
| **Operis OAK** | Excel add-in from a model-audit firm | Structure review, finding errors, comparing versions | **No** (not found) | **No** | Not published |
| **Tracelight** | **AI** Excel add-in, plus a **free web upload audit** | Formula errors, broken references, circular references, hard-codes, logic and "model context" errors, units and signs; **severity** per finding | Shows severity, but **doesn't say whether it is measured by recalculation** | **Yes:** "Fix it" / "Fix all"; no public statement that fixes are checked by recalculation | Free audit (limited, email sign-up); **Pro $40/month** |
| **Microsoft Copilot in Excel** | General AI assistant; Agent Mode makes multi-step edits after you approve the plan | Can find formulas that return errors and explain or fix them; no dedicated audit checks | **No** | **Yes:** written by the LLM, not checked by recalculation | about **$30/user/month** (enterprise), about $18–21 (business), plus Microsoft 365 |
| *Claude / ChatGPT for Excel* | General AI assistants that build and audit models | Whatever you ask them; no fixed checks | No | Yes, written by the LLM | Included in about $17–20/month plans |
| *Excel built-in (free)* | Error-checking rules; Inquire add-in | Inconsistent formula, formula omits adjacent cells, and others (R3). Inquire only in enterprise editions on Windows. | No | No | Included |

**What the table shows:**
- **No tool we found measures impact by recalculation** ("fixing this changes Enterprise Value by 7.2%").
- **Only AI tools suggest fixes**, and none says the fix is checked by recalculation before you accept it. That gap matters more now that the same AI tools also write the models (finding 3).
- **Tracelight is the closest competitor** (AI, free upload, severity, one-click fixes). Its "2× more accurate" claim is its own; we found no independent test.
- **Price:**
  - classic tools: hundreds of dollars per user per year, or by quote
  - Tracelight Pro: $480/year
  - the SheetGuard MVP: free (R9)
- Prices come from third-party listings that often disagree. Check them on each vendor's page before any public comparison.

## Decision

1. **The problem is current and growing:**
   - recent public cases with large losses: B.C. (2026, C$1.46B, the biggest error a dragged formula), Thurgau (2025)
   - finance still runs on spreadsheets: 96% of FP&A professionals (AFP 2025)
   - regulators now treat spreadsheets as models (PRA SS1/23, 2024)
   - since 2025–26, AI tools write formulas faster than people check them, and the best are wrong about 1 time in 6 (FinSheet-Bench 2026)
2. **Our one-line differentiator:**
   > **AI and people write spreadsheet formulas faster than anyone can check them. SheetGuard finds the errors, measures how much each one changes your key results by recalculating the model, and proposes fixes that are proven by recalculation before you approve them.**

   It is backed by what no competitor we found states publicly:
   - **measured impact:** counterfactual recalculation (R5), for example "Enterprise Value +7.2%"
   - **verified fixes:** shown only if recalculation confirms them (R7, R8); a person approves
   - **code decides, not the LLM:** detection and numbers come from code; the LLM explains and never hides a finding (R3, R5, R7)
   - **published accuracy:** recall and precision on a public benchmark (R6), not a marketing claim
3. **Target users for the MVP:** individual analysts (including those using AI to build models), founders and students. Free, in the browser, no install.
4. **Evidence for the pitch and README, in this order:**
   1. B.C. 2026 (a dragged formula, an MVP error type)
   2. AI error rates (FinSheet-Bench 2026)
   3. AFP 2025 spreadsheet use
   4. PRA SS1/23

   Older cases (London Whale, Reinhart–Rogoff) only as background. The 94% only with the wording in finding 6.
5. **Open items:**
   - Read the Thorne & Collins paper to confirm the 71/121 figure.
   - Find the Wall Street Prep original, or drop that line.
   - Check competitor prices on the vendors' own pages.
   - **Optional:** run Tracelight's free audit on 2–3 *public* benchmark files with planted errors and compare its findings with ours. Uploading is your decision; check its terms of use first.
   - **Later:** add an "AI-built model" track to the benchmark (R6). Have an AI tool build a model, then measure what SheetGuard finds in it.

## Sources
**Recent incidents**
- B.C. gas revenue error (2026): [CTV News](https://www.ctvnews.ca/vancouver/article/bc-confirms-146b-in-gas-revenue-forecast-errors/), [Castanet: four human errors](https://castanet.net/edition/news-story-629934-3-.htm), [Global News](https://globalnews.ca/news/12044918/bc-gas-revenue-forecast-errors/), [CTV: deficit up $450M](https://ctvnews.ca/vancouver/article/bcs-deficit-forecast-up-450m-to-138b-after-calculation-errors-on-gas-royalties)
- Canton of Thurgau (2025): [bluewin](https://www.bluewin.ch/en/news/switzerland/canton-of-thurgau-makes-excel-error-costing-millions-2605366.html)
- UK MoD Afghan data (2025): [Judiciary press summary](https://www.judiciary.uk/wp-content/uploads/2025/07/MoD-v-Global-press-summary-final.pdf), [Al Jazeera](https://www.aljazeera.com/news/2025/7/17/how-were-identities-of-thousands-of-afghan-refugees-leaked-by-uk-military), [Irish Times](https://www.irishtimes.com/world/uk/2025/07/15/uk-set-up-secret-afghan-immigration-scheme-after-data-leak)
- Local budgets: [Onley](https://citizenportal.ai/articles/11132837/virginia/accomack-county/onley/onley-council-fixes-15000-spreadsheet-error-sends-revised-202526-budget-to-public-hearing), [Sullivan](https://citizenportal.ai/articles/10369952/maine/hancock-county/sullivan/board-finds-13m-spreadsheet-error-in-draft-budget-asks-staff-to-resubmit)
- [EuSpRIG horror stories](https://eusprig.org/research-info/horror-stories/), [Wikipedia: List of spreadsheet mistakes](https://en.wikipedia.org/wiki/List_of_spreadsheet_mistakes)

**Research**
- [Thorne & Collins (2026), Anatomy of a Spreadsheet Failure, arXiv:2609.31815](https://arxiv.org/abs/2609.31815)
- [Croll (2026), EuSpRIG at 25, arXiv:2612.07519](https://arxiv.org/pdf/2612.07519)
- [Poon et al. (2024), Spreadsheet quality assurance: a literature review, Frontiers of Computer Science](https://link.springer.com/article/10.1007/s11704-023-2384-6); [phys.org coverage](https://phys.org/news/2024-08-business-spreadsheets-critical-errors.html)
- [FinSheet-Bench (2026), arXiv:2603.07316](https://arxiv.org/abs/2603.07316)
- [MBABench-2.0 (2026), arXiv:2610.31711](https://arxiv.org/pdf/2610.31711)
- [Practitioner guide on AI-built models (2026)](https://blog.cblanalytics.com/posts/2026-02-25-A-New-Methodology/resources/AI_Spreadsheet_Tools_Guide_Feb2026.html), [AI financial model errors](https://airisingtrends.com/ai-spreadsheet-analysis-audit-workflow/)
- Panko's 94%: [SOA CompAct (2008)](https://www.soa.org/4936a1/globalassets/assets/library/newsletters/compact/2008/january/com-2008-iss26-campbell.pdf), [Panko (2016), What We Don't Know About Spreadsheet Errors Today, arXiv:1602.02601](https://arxiv.org/abs/1602.02601)

**Surveys and regulation**
- AFP 2025 and FP&A Trends 2025 (summaries): [Aleph: FP&A statistics](https://www.getaleph.com/answers/fpa-statistics-forecasting-spreadsheets-ai-adoption)
- [Bank of England: SS1/23 Model risk management principles for banks](https://www.bankofengland.co.uk/prudential-regulation/publication/2023/may/model-risk-management-principles-for-banks-ss), [Deloitte on SS1/23 and EUCs](https://www.deloitte.com/uk/en/blogs/ecrs/countdown-to-compliance-with-ss1-23-model-risk-management.html), [KPMG (2026)](https://kpmg.com/xx/en/our-insights/regulatory-insights/beyond-compliance.html)

**AI tools in Excel**
- [Anthropic: agents for financial services](https://www.anthropic.com/news/finance-agents), [Best AI tools for financial analysts 2026](https://handsoff.finance/reviews/best-ai-tools-for-financial-analysts-and-modeling)

**Older cases**
- London Whale: [Bloomberg](https://www.bloomberg.com/news/articles/2013-01-16/jpmorgan-halves-dimon-pay-says-ceo-responsible-for-lapses-1-), [Business Insider](https://www.businessinsider.in/finance/how-the-london-whale-debacle-is-partly-the-result-of-an-error-using-excel/articleshow/21358120.cms)
- Reinhart–Rogoff: [New Statesman](https://www.newstatesman.com/business/economics/2013/04/statistic-cited-defend-austerity-partially-based-excel-error)
- TransAlta: [The Register](https://www.theregister.com/content/67/31298.html)
- Barclays/Lehman: [Finextra](https://www.finextra.com/newsarticle/19135/excel-error-leaves-barclays-with-unwanted-lehman-assets)
- Fannie Mae: [Las Vegas Sun (AP)](https://m.lasvegassun.com/news/2003/oct/30/fannie-mae-corrects-errors-in-results/)
- PHE: [GOV.UK](https://gov.uk/government/news/phe-statement-on-delayed-reporting-of-covid-19-cases)

**Competitors**
- [Macabacus model auditing](https://macabacus.com/lp/excel-model-auditing), [Macabacus pricing](https://macabacus.com/pricing)
- [CIMCON XL Audit](https://www.cimcon.com/products/solutions-xl-audit)
- [PerfectXL on Capterra](https://www.capterra.com/p/254851/PerfectXL-Explore/)
- [Operis OAK5](https://www.operis.com/operis-launch-oak5-the-latest-version-of-the-worlds-favourite-financial-modelling-software/)
- [Tracelight free audit](https://tracelight.ai/excel-audit), [Tracelight model review docs](https://www.tracelight.ai/docs/model-review), [Tracelight on Microsoft Marketplace](https://marketplace.microsoft.com/en-us/product/wa200008399?tab=overview)
- [Copilot in Excel 2026: Agent Mode and prices](https://sirumarqureshi.com/blog/copilot-in-excel/) (secondary; check Microsoft's page)
- [Microsoft: Spreadsheet Inquire](https://support.microsoft.com/en-us/office/analyze-a-workbook-with-spreadsheet-inquire-5991e8fa-f1c1-401a-ae3f-469384ae3e3b)
- R2, R3, R5, R6, R7, R8, R9: [research notes](README.md)
