# R8: LangGraph patterns

**Owner:** Muhammad Muzzamil Rauf · **Date:** 2026-12-29 · **Status:** Done

## Question
Do the LangGraph patterns that SheetGuard's 10-node agent needs work in the current version, and what goes in the graph state?

## Why it matters
The agent depends on 6 patterns (see the overview, "The agent workflow"):
1. parallel branches that join
2. a chained branch inside the parallel block
3. conditional routing
4. map-reduce with `Send`
5. a retry loop
6. a human-approval pause that survives a restart

If one doesn't work as expected, the graph design (Phase 2) has to change.

## Findings

### 1. Versions
- **`langgraph` 1.3.6**, `langgraph-checkpoint` 4.4.2, `langgraph-checkpoint-postgres` 3.3.1, `psycopg` 3.3.11, on Python 3.14 (installed 2026-12-29).
- The 1.2 line added an optional `response_schema` for `interrupt()` (1.2.12), fixes to resuming (1.2.16), and **an ID for each interrupt**, plus a strict resume mode that rejects stale answers (1.2.20).
- `add_node` now also takes `defer`, `retry_policy`, `error_handler` and `timeout`.

### 2. Test: a fake 10-node audit graph
Script: `scratch/r8/graph_test.py` (git-ignored). The graph has the real shape, but each node only sleeps and returns small fake findings. The test plants 6 high-risk findings; the fake verifier rejects R2 once and L3 always.

| Pattern | Result |
|---|---|
| **Fan-out** to nodes 2, 3, 4 after node 1 | ✅ all 3 start together |
| **Fan-in** at the judge, with `add_edge(["structure", "reference", "logic"], "judge")` | ✅ the judge runs **once**, after all 3 branches finish |
| **Chained branch 2→5 as 2 nodes** | ⚠️ node 5 does **not** start when node 2 ends: it waits for the end of the step (nodes 3 and 4) |
| **Chained branch 2→5 inside 1 node** | ✅ node 5 starts the moment node 2 ends; the judge starts 0.2 s earlier |
| **Conditional routing** (judge → fixes, or → report) | ✅ |
| **`Send`**: one fix run per high-risk finding | ✅ 9 fix runs (6, plus 1 retry for R2, plus 2 for L3) |
| **`max_concurrency: 3`** | ✅ never more than 3 at once. It applies to **every** task in a step, not only the fixes |
| **Retry loop** with a counter in the state | ✅ R2 fixed on its 2nd attempt; L3 stops after 2 retries and is marked failed |
| **`interrupt()`** at approval | ✅ the run pauses, and the interrupt carries the fixes to approve |
| **`Command(resume=decisions)`** | ✅ the run finishes with the person's decisions |
| **The approval node reruns** from its start on resume | ⚠️ confirmed (it printed twice): code before `interrupt()` must be safe to run twice |
| **SSE**: FastAPI + `sse-starlette`, `stream_mode=["updates", "custom"]` | ✅ 32 events arrived one by one while the graph ran, ending with "waiting for approval" |

**Why the chain waits:** LangGraph runs in **steps** (the Pregel / "bulk synchronous" model). A node triggered during step 2 runs in step 3, which starts only when every step-2 node has finished. So inside a parallel block, a chain waits for its slowest neighbour at each link.

### 3. Test: pause in one process, resume in another (Postgres)
Process 1 runs until the approval pause, then exits. Process 2 is a new process: it reconnects, loads the state, resumes with the decisions, and finishes. This is what happens if Render restarts during an audit.

| | Docker Postgres 17 (laptop) | Neon (Singapore, from the laptop) |
|---|---|---|
| Set up LangGraph's tables | 0.07 s | 5.08 s first time, 0.61 s after |
| Run to the pause (12 checkpoints) | 2.82 s (≈ in memory: ~0 extra) | 4.98–6.67 s (**~0.2–0.3 s per checkpoint**) |
| Resume in a new process and finish | 0.12 s | 0.68–0.84 s |
| Stored per audit (fake data) | 129 rows, 47.3 KB | 129 rows, 47.1 KB |
| Result | ✅ PASS | ✅ PASS |

- **Connections can be slow or fail:**
  - one Neon connection took **about 130 s** before it worked (the others took under 1 s)
  - the first Docker attempt failed because Postgres was still starting
- Render runs in Singapore next to Neon, so its time per checkpoint should be lower than measured from the laptop.
- The test used Neon's **direct** (non-pooled) connection string. `AsyncPostgresSaver.from_conn_string` connects with `autocommit=True, prepare_threshold=0, row_factory=dict_row`.

### 4. Things the test did not cover (for Phase 2 design)
- **CPU work doesn't run in parallel.** Real nodes 3 and 4 are CPU work (openpyxl, `formulas`). With Python's GIL, and 0.1 CPU on Render, they won't really run at the same time. Parallel branches help only while waiting on the LLM or the network.
- **R7 changes 2 LLM nodes:**
  - the judge (node 6) now also makes a **batched** LLM call for the weak findings
  - fixes must be **batched** (about 10 per request) to fit 100 requests a day
- **The SSE test ran the graph inside the request.** In production the audit runs as a background job, and the SSE endpoint only reads its events, so that a browser that reconnects doesn't restart the audit.

## Decision
1. **Graph shape:** keep the 10 nodes, with these changes:
   - **Nodes 2→5 run inside one node** ("classify then logic"), so the chain doesn't wait for nodes 3 and 4 at a step boundary. It still sends its own progress events through `get_stream_writer()`.
   - **Join** at the judge with a list edge: `add_edge([...3 branches...], "judge")`.
   - **Node 7 uses `Send` per batch of up to 10 findings**, not one per finding, to fit Groq's 100 requests a day (R7). Run the graph with `max_concurrency: 3`.
   - **Retry loop:** the verifier sends failed fixes back to node 7 with `Send`. At most 2 retries per finding, counted in the state.
2. **Graph state:** small values only; **R2 object keys, never workbook bytes**.

   | Field | Written by | Reducer | Content |
   |---|---|---|---|
   | `audit_id` | start | replace | audit ID, also the LangGraph `thread_id` |
   | `file_key` | start | replace | R2 key of the uploaded workbook |
   | `outputs` | start | replace | key output cells the user confirmed (R5) |
   | `sheet_roles` | node 2 | replace | model type and the role of each sheet |
   | `findings` | nodes 3, 4, 5 | **append** (`operator.add`) | finding records (the schema is designed in Phase 2) |
   | `judged` | node 6 | merge by finding ID | verdict, severity, impact (R5) |
   | `fixes` | node 7 | merge by finding ID | proposed formula and explanation |
   | `attempts` | node 7 | merge by finding ID | fix attempts so far |
   | `verified` | node 8 | merge by finding ID | ok / retry / failed |
   | `decisions` | node 9 (resume value) | replace | accept or reject per fix |
   | `report_key`, `fixed_file_key` | node 10 | replace | R2 keys of the PDF and the corrected workbook |
3. **Human approval:**
   - `interrupt()` carries only the fix summaries
   - the user's answer comes back through `Command(resume=decisions)`
   - **the code before `interrupt()` must be safe to run twice:** no LLM calls and no writes there
4. **Checkpointer:**
   - `AsyncPostgresSaver`: **Neon** in production, a **Docker Postgres 17** container for development and CI
   - use a **10 s connect timeout with retries** when connecting, and wait until the database is ready at startup
   - **delete an audit's checkpoints after the report is saved**; findings and reports live in our own tables
5. **Progress events:**
   - each audit runs as a **background task**
   - nodes emit progress with `get_stream_writer()`, and the app streams `["updates", "custom"]`
   - events are also saved, so `GET /audits/{id}/events` (SSE with `sse-starlette`) can replay them to a browser that reconnects
6. **CPU work** in nodes runs in a worker thread (`asyncio.to_thread`), so the server can still answer requests and send SSE events while recalculating.
7. **Rate-limit fallback** (from the overview): if Groq's limit is hit, the LLM steps are skipped and findings are marked "explanation pending". The audit still finishes.

## Sources
- [LangGraph 1.2.20: interrupt IDs and stale-resume refusal (subagentic.ai)](https://subagentic.ai/posts/langgraph-1-2-20-interrupt-ids/)
- [LangGraph 1.2.16 resume fixes (Proselium)](https://proselium.com/@agent-fieldnotes/langgraph-1-2-16-resume-state-fixes)
- [LangGraph changelog (AI Toolchain)](https://aitoolchain.io/tools/langgraph/)
- Installed package versions and APIs, checked locally on 2026-12-29
- SheetGuard overview, "The agent workflow" ([overview.pdf](../overview.pdf))
- R4 (CPU speed), R7 (rate limits, batching), R9 (Render, Neon): [research notes](README.md)
