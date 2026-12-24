# SheetGuard: project plan

We work in three phases, in order. Each phase ends with a gate: we don't start the next phase until the gate is met.

| Phase | What | Length | Gate to move on |
|---|---|---|---|
| 0 | Setup: accounts, tools, repo layout | 1 day | Every account works, every tool is installed |
| 1 | Research: answer the open questions | ~1 week | Every research note is written and has a decision |
| 2 | Design: write down the decisions | 2–3 days | Schemas, API and graph design are reviewed |
| 3 | Development: the 4-week build plan | 4 weeks | Live demo on Render |

---

## Phase 0: Setup (no code)

### 0.1 Tools on your machine
- [ ] Python 3.12 (installed through uv)
- [ ] uv
- [ ] Node.js LTS and pnpm
- [ ] Docker and Docker Compose
- [ ] Ollama, plus one local model (see R7 for which one fits your RAM)
- [ ] Git, with the GitHub CLI `gh`
- [ ] Microsoft Excel or LibreOffice, to open and check test workbooks

### 0.2 Free accounts (write down each limit at sign-up in `docs/research/R9-free-tiers.md`)
- [ ] GitHub repository (this one), with branch protection on `main`
- [ ] Groq: create an API key and note the daily limits of each model
- [ ] Neon (Postgres)
- [ ] Cloudflare R2: one bucket for workbooks and reports
- [ ] Langfuse Cloud
- [ ] Vercel (frontend)
- [ ] Render (backend)

Keep keys in a password manager. They never go into git.

### 0.3 Repo layout (folders and documents only)
```
Sheet_Guard/
├── README.md
├── docs/
│   ├── PLAN.md              # this file
│   ├── overview.pdf         # the team overview
│   ├── research/            # one note per research item (R1–R10)
│   ├── decisions/           # ADRs: one short file per decision
│   └── design/              # schemas, API contract, graph design
├── backend/                 # created in Phase 3 with `uv init`
├── frontend/                # created in Phase 3 with pnpm
├── workbooks/               # Excel financial models for research and testing
└── scratch/                 # git-ignored: throwaway research scripts
```

### 0.4 Ways of working
- One GitHub issue per research item and per build task. A GitHub Project board with the columns To do, Doing, Done.
- Branch per task, then a pull request into `main`.
- Each decision becomes an ADR in `docs/decisions/`, e.g. `0001-recalc-engine.md`: context, options, decision, consequences.

**Gate:** every account is created and every tool runs its `--version`.

---

## Phase 1: Research

Each item produces one note in `docs/research/`. Each note ends with a **Decision** section. A note without a decision is not done.

### R1: Problem, users and competitors
- Collect 5–8 documented spreadsheet-error cases with sources (London Whale, Reinhart–Rogoff, Fannie Mae, Barclays/Lehman, the UK COVID test-and-trace error, and others).
- Replace the "94%" line with wording that holds up: it comes from a review of older audits that covered a small sample of spreadsheets.
- Compare competitors in a table: Macabacus, CIMCON XLAudit, PerfectXL, Operis OAK, Tracelight, Microsoft Copilot in Excel. For each one: what it detects, whether it measures impact, whether it suggests fixes, and its price.
- **Decision:** our one-line differentiator. Draft: impact measured by recalculation, plus verified fixes approved by a person.

### R2: Error taxonomy and MVP scope
- Read the error taxonomies of Panko and of Rajalingham et al. (EuSpRIG papers).
- List every error type, with an example, how to detect it, and whether code or the LLM detects it.
- **Decision:** which error types are in the MVP. Suggested: pattern break, wrong SUM range, hard-coded number in a formula row, reference to an empty cell, circular reference, broken link.

### R3: Prior art on detection methods
- Read ExceLint (Barowy et al., 2018). It finds pattern breaks with reference vectors, which is close to our node 3.
- Read CUSTODES, AmCheck and Hermans' work on spreadsheet "smells".
- Learn the R1C1 notation idea: formulas that are the same pattern look identical in R1C1, so a pattern break shows up as a different string.
- **Decision:** the detection method for each MVP error type.

### R4: Spreadsheet engine feasibility (the biggest technical risk)
- Compare the Python libraries `formulas`, `pycel` and `openpyxl` (openpyxl parses only and does not calculate).
- Test them on 3–5 real financial models:
  - Which Excel functions are missing (XLOOKUP, dynamic arrays, INDIRECT, OFFSET)?
  - How long does a full recalculation take, and how much memory does it use?
  - Can we recalculate only the cells downstream of one changed cell?
- **Decision:** the engine to use, what happens to cells it cannot calculate, and the maximum file size.

### R5: How "impact" is measured
- Define the counterfactual for each error type: what value we substitute before we recalculate. For example, a pattern break gets the formula its neighbours use, and a hard-coded number gets the formula of its row.
- Define the output cells: does the user choose them, or do we detect them (cells that nothing else depends on)?
- Define the impact score (absolute change, % change) and the cut-off for "low impact".
- **Decision:** the impact formula and the threshold.

### R6: Benchmark dataset
- Find sources of workbooks and check each licence: the Enron spreadsheet corpus, EUSES, FUSE, and free model templates (CFI, Wall Street Prep, and others).
- Design the error injection: which errors, how many per workbook, and how we store the expected findings.
- Define the metrics: recall (share of injected errors caught), precision (share of findings that are false alarms), and the score that CI enforces.
- **Decision:** the benchmark workbooks, the injection rules and the target scores. This answers open question 1.

### R7: LLM choice
- Groq: which models are free now, their daily request and token limits, and their context sizes.
- Ollama: which models fit your RAM (e.g. qwen2.5:7b, llama3.1:8b), and their speed.
- Context packing: how to describe a 20-sheet model to an LLM within its context (sheet summaries, the formula patterns in R1C1, the labels next to cells).
- Test 5 sample prompts for classification and fixes on both providers.
- **Decision:** the production model and the local model. This answers open question 2.

### R8: LangGraph patterns
- Confirm how each pattern works in the current version, with a small throwaway script in `scratch/` that is not committed:
  - fan-out and fan-in, including a chained branch (2→5) joining at node 6
  - `Send` for map-reduce, with a limit of 3 runs at once
  - the retry loop with a counter
  - `interrupt()` and `Command(resume=...)` with the Postgres checkpointer
  - streaming node events to SSE
- **Decision:** the graph state schema, and what goes in it. Store file keys only, never the workbook.

### R9: Free tiers and hosting
- Check each limit at sign-up and record it.
- Check that `weasyprint` runs in a Docker image that fits Render's 512 MB, since it needs system libraries.
- Check Render's sleep after idle and how long a wake takes. Do long audits survive it?
- **Decision:** the hosting setup, and what we do if a limit is hit.

### R10: Security and privacy
- Upload risks: zip bombs, `.xlsm` files with macros, very large files, external links.
- Data: how long we keep files, deleting a user's data, and what is sent to Groq.
- Auth basics: JWT expiry and password hashing.
- **Decision:** upload rules, the retention policy and a privacy note for users.

### Also decide in Phase 1
- Open question 3: does node 5 (logic check) ship in week 3 or after the demo? We recommend after the demo, unless R7 shows it is cheap.

**Gate:** R1–R10 are written, each with a decision, and reviewed by the team.

---

## Phase 2: Design (documents, no code)

Write these in `docs/design/`:

1. **Finding schema.** The fields every detector returns: id, sheet, cell, error type, detector, confidence, reason, impact, suggested fix, status.
2. **Graph state.** The LangGraph state: fields, which node writes each one, and the reducers for parallel branches.
3. **Graph diagram.** The final 10 nodes, the edges and the routing conditions.
4. **API contract.** Every endpoint (`POST /audits`, `GET /audits/{id}`, `GET /audits/{id}/events`, `POST /audits/{id}/decisions`, auth), with request, response and errors.
5. **Database schema.** The users, audits, findings and decisions tables, and the audit status values (queued → running → awaiting_review → done / failed).
6. **SSE events.** The list of events and their payloads.
7. **UI wireframes.** Upload, progress, graph view, findings list, review screen and downloads, as sketches only.
8. **Report template.** What the PDF contains.

**Gate:** the team reviews the design documents and agrees on them.

---

## Phase 3: Development (the 4-week plan from the overview)

| Week | Goal | Done when |
|---|---|---|
| 1 Foundation | uv backend, pnpm frontend, Docker Compose, auth, upload to R2, parser, dependency graph, graph view | A workbook uploads and its graph shows in the UI |
| 2 Detection | Nodes 3 and 4, the error-injection benchmark, the benchmark in CI | First recall and precision scores, run in CI |
| 3 Agent | LangGraph wiring, the judge and impact, fix generator, verifier, approval pause, SSE | One audit runs end to end with approval |
| 4 Ship | PDF report, Langfuse, CI/CD, deploy to Vercel and Render | Live demo link works |

Each week ends with something that runs, a short demo, and the benchmark score.

---

## Next step

Start Phase 0. Then work through R4 (engine feasibility) and R6 (benchmark data) first, because they carry the most risk and the other decisions depend on them.
