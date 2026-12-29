# R7: LLM choice

**Owner:** Muhammad Muzzamil Rauf · **Date:** 2026-12-29 · **Status:** Done

## Question
Which LLM should SheetGuard use in production and for local development, and how do we describe a large workbook to it within the free limits?

## Why it matters
The LLM judges the weak-rule findings from R3, explains every finding, and proposes fixes. The free tier's limits decide how many audits a day SheetGuard can run. This answers open question 2 in the plan.

## What the LLM does, and what it never does
- **It does:** judge whether a weak-rule finding is a real error, explain each finding in plain words, and propose a fixed formula.
- **It never does:**
  - **calculations:** all values come from the `formulas` engine, which matched Excel on 100% of cells (R4)
  - **change the file:** every fix is checked by recalculation (the verifier) and approved by a person
  - **delete a finding:** see the Decision

## Findings

### 1. Free LLM APIs (December 2026)
| Provider | Free limits | Notes |
|---|---|---|
| **Groq** | **100 requests/day and 8,000 tokens/minute, per model** (confirmed from our account's response headers) | Cut in December 2026; earlier reports say 1,000/day |
| OpenRouter `:free` models | 50 requests/day (1,000 after buying $10 of credits) | Some providers may train on prompts |
| Google Gemini | Set per project, shown only in AI Studio | Free-tier prompts may be used to improve Google products and read by human reviewers |
| Cerebras | No renewing free tier since about October 2026; $5 trial credit with a card | |
| **Ollama (local)** | Unlimited | **Can't run on Render** (512 MB of RAM); development only |

**Text models on our Groq account:** `qwen/qwen3.8-27b` (preview), `openai/gpt-oss-120b`, `openai/gpt-oss-20b`, all with 131,072-token context; `allam-2-7b` (4,096). The others are speech, safety or guard models.

### 2. Context packing
We never send the whole workbook. Each finding gets only its **local context** (about 250–300 tokens):
- sheet, cell and formula, plus the rule's reason in plain words
- the row label (text to the left) and the column header (text above)
- the 4 neighbouring cells, and 2 cells further left and above, with formulas and saved values
- up to 8 referenced cells, with their values (or "empty")

**10 findings per request** is about 3,000 prompt tokens. Even a 20-sheet model costs only as much as its number of findings. Later, sheet summaries can be added for the "one-off cell" errors that R3 couldn't find.

### 3. Free-tier pitfalls found while testing
- **"Request too large" (HTTP 429)** happens for 2 reasons:
  - without `max_completion_tokens`, Groq assumes a very long answer and counts it against the 8,000 tokens/minute, so a request can be too large however long you wait
  - with the cap set (4,000), it means "not enough tokens left in this minute", and waiting for the reset (`x-ratelimit-reset-tokens`) fixes it
- **One broken item in a JSON reply** must not throw away the whole batch. Keep the valid answers.
- At 8,000 tokens/minute, **about 2 requests per minute**: 60 findings take about 4 minutes. Audits must run as background jobs (R9).

## Tests run
Script: `scratch/r7/judge_test.py` (git-ignored). The test set is **60 weak-rule findings from R3**:
- **30 real errors:** planted by the R6 injection script, so the answer key knows the cell and the original formula
- **30 false alarms:** flags on the clean copies; a few may be real mistakes in the original templates (not checked by hand)

Settings: 10 findings per request, temperature 0, JSON mode, `reasoning_effort: low` for gpt-oss. Groq runs used about 6 requests per model.

| Model | Real errors confirmed | False alarms rejected | Overall right | Precision before → after | Exact fixes | Time |
|---|---|---|---|---|---|---|
| **Groq qwen3.8-27b** | 19/30 (63%) | **28/30 (93%)** | **47/60 (78%)** | 50% → **90%** | **15/19 (79%)** | 266 s |
| Groq gpt-oss-120b | **23/30 (77%)** | 20/30 (67%) | 43/60 (72%) | 50% → 70% | 8/23 (35%) | 113 s |
| Groq gpt-oss-20b (first run) | 9/30 (30%) | 20/30 (67%) | 29/60 (48%) | 50% → 47% | 2/9 (22%) | 72 s |
| Ollama qwen2.5:3b (local CPU) | 18/30 (60%) | 19/30 (63%) | 37/60 (62%) | 50% → 62% | 1/18 (6%) | **2,007 s** |

- **Qwen 3.8 is the best judge and by far the best fixer.** Its weakness: it calls about a third of the real errors false alarms, which is why the Decision says the LLM never deletes a finding.
- **gpt-oss-120b keeps more real errors** but lets more false alarms through, and its fixes are weak. It has its own 100-request daily quota, so it makes a good backup.
- **gpt-oss-20b is worse than no filter**: precision drops after it.
- **The local qwen2.5:3b** takes about 33 s per finding and almost never gives the right fix. It's useful only for testing the pipeline offline. A 7B model wasn't tried: 4.7 GB on a 7.1 GB machine, and the 3B result suggests that size isn't the main gain.
- **Small sample** (60 findings, 1 run each). Rerun this test before changing the model or the prompt.

## Decision
1. **Production model: `qwen/qwen3.8-27b` on Groq**, for judging, explaining and proposing fixes.
2. **Backup: `openai/gpt-oss-120b` on Groq**, used when Qwen's daily quota runs out, or if Groq removes the Qwen preview. Not gpt-oss-20b.
3. **Local model: Ollama `qwen2.5:3b`**, only for offline development and pipeline tests, never for scores. Don't pull a 7B model for now.
4. **The LLM never deletes a finding.** It only sorts them:
   - strong-rule findings are always reported; the LLM only explains them
   - weak-rule findings the LLM rejects go to a **"low priority, please check"** section, so nothing a rule found is hidden
5. **Every fix is verified** by recalculating the model, and **applied only after a person approves it**.
6. **Context packing:** each finding gets only its local context (formula, neighbours, labels, referenced cells), 10 per request, JSON mode, temperature 0, `max_completion_tokens` 4,000.
7. **Free-tier budget:**
   - 100 requests/day per model is about 30 audits/day with about 20 weak findings each
   - cache verdicts by (workbook hash, cell, formula), so re-running an audit costs no requests
   - handle "too large" by waiting for the token reset, then splitting the batch
8. **One provider-agnostic client** (OpenAI-compatible API: Groq and Ollama both support it), with the model names in config, so swapping models needs no code change.
9. **Moved to R10:** what Groq keeps or logs from free-tier prompts (data privacy for users' workbooks).

## Sources
- [Groq rate limits (official docs)](https://console.groq.com/docs/rate-limits); our account's `x-ratelimit-*` response headers, 2026-12-29
- [Groq free tier rate limits, December 2026 (LuciQA)](https://luciqa.com/blog/groq-free-tier-rate-limits/)
- [Groq Free Tier 2026: limits, pricing and what changed (AgentDeals)](https://agentdeals.dev/vendor/groq)
- [Groq Free Tier: rate limits per model (BenchLM)](https://benchlm.ai/free-tier/groq)
- [Free LLM APIs in 2026 compared (OpenRouter)](https://openrouter.ai/blog/tutorials/free-llm-apis-compared/)
- [Free LLM APIs in 2026: models, limits and training terms (Requesty)](https://www.requesty.ai/blog/free-llm-apis)
- [Free LLM API (2026): 6 options with their real daily limits (ContinuumCode)](https://continuumcode.ai/guides/free-llm-api/)
- R3 (weak-rule findings): [R3-prior-art.md](R3-prior-art.md); R4 (calculation accuracy): [R4-recalc-engine.md](R4-recalc-engine.md)
