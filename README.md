# SheetGuard

SheetGuard is an AI auditor for Excel financial models. It maps every formula and finds hidden errors: broken patterns, hard-coded numbers and wrong ranges. A multi-node agent then measures how much each error changes the final result, suggests a verified fix, and lets a human approve it before it writes the audit report.

## Status

Phase 0 (setup). See [the plan](docs/PLAN.md).

## Repository layout

| Path | What it holds |
|---|---|
| [docs/PLAN.md](docs/PLAN.md) | The phased plan: setup, research, design, development |
| [docs/overview.pdf](docs/overview.pdf) | The project overview for the team |
| [docs/research/](docs/research/) | One note per research item (R1–R10) |
| [docs/decisions/](docs/decisions/) | Architecture decision records (ADRs) |
| [docs/design/](docs/design/) | Schemas, API contract and graph design |
| [workbooks/](workbooks/) | Excel financial models used to research and test SheetGuard |
| `backend/`, `frontend/` | Created in Phase 3 |
