# Wealth Assistant

Local, internet-free cashflow tracker: type ledger lines in a **Notepad**, a background **worker** recomputes figures into SQLite, and a **Dashboard** shows live charts over SSE. No network at runtime.

## Goals

Aligned with [`docs/goal.md`](docs/goal.md):

1. **Offline-first cashflow entry** — user-typed notepad ledger.
2. **Rule-based categorization** — `Categorizer` / `RuleCategorizer`: keyword and regex tables, user overrides, saved merchant overrides table, `uncategorized` fallback.
3. **Always-fresh derived figures** — worker recomputes totals, inflow/outflow, category breakdown, last-7 and last-30 day spend, monthly surplus; pushes updates over SSE.
4. **Interactive dashboard** — Recharts, date/category filters, drill-down to underlying transactions.
5. **Simulatable & testable** — seeded ledger generator and injectable clock for deterministic demos and CI.

**Out of scope for this slice:** document Q&A, goal extraction, feasibility, allocation, portfolio screens, multi-currency FX, auth, brokers.

## What the app does

| Surface | Role |
|---------|------|
| **Notepad** tab | Free-typed transaction lines; autosave; per-line parse feedback; seed buttons for sample / persona ledgers |
| **Worker** (backend) | Detects note version changes; parses → categorizes → aggregates; writes snapshot; emits SSE |
| **Dashboard** tab | Inflow/outflow, category pie, monthly surplus bars, last-7/30 spend; filters; click-to-drill-down |

Stack: React 19 + Vite + Recharts (port `5174`) · FastAPI + SQLite + SSE (port `8000`).

## Directory structure

```
.
├── README.md
├── .gitignore
├── pytest.ini
├── docs/                     # plan, goal, status, test_report, Issues
├── backend/                  # FastAPI API, store, worker, sim
│   ├── requirements.txt
│   └── app/
│       ├── main.py           # HTTP + SSE routes
│       ├── config.py         # currency, DB path, env
│       ├── parser.py
│       ├── categorizer.py    # RuleCategorizer
│       ├── aggregate.py
│       ├── store.py          # SQLite
│       ├── worker.py
│       ├── events.py         # SSE hub
│       ├── sim.py            # seeded ledger generator + personas
│       └── ports/            # Categorizer, ClockPort, NoteStorePort
├── frontend/                 # Vite React UI
│   ├── package.json
│   ├── vite.config.js        # proxies /api → :8000; dev port 5174
│   └── src/
│       ├── App.jsx           # tabs + SSE
│       ├── api.js
│       ├── screens/          # Notepad.jsx, Dashboard.jsx
│       └── utils/format.js
└── tests/                    # pytest (PYTHONPATH=backend)
    ├── conftest.py
    ├── test_*.py
    └── data/                 # sample notes + seeded ledgers
```

Simulation code lives in `backend/app/sim.py`.

## Note line format

```
2026-12-10 -45.50 groceries lulu
+5000 salary
2026-12-01 1200 #rent apartment
// comments ignored
```

| Piece | Rules |
|-------|--------|
| Date | Optional `YYYY-MM-DD`; defaults to today (injectable clock) |
| Amount | Optional `+` / `-`; bare number = **outflow** |
| Description | Remainder of the line |
| `#category` | Optional explicit tag; otherwise rule categorizer assigns |
| Comments | `//`, `;`, `--`, or `# ` (hash + space) skip the line |

## Configuration

All local; no secrets required.

| Variable | Default | Meaning |
|----------|---------|---------|
| `WEALTH_ASSISTANT_CURRENCY` | `INR` | Display currency code |
| `WEALTH_ASSISTANT_CURRENCY_SYMBOL` | `₹` | Symbol |
| `WEALTH_ASSISTANT_DB` | `backend/data/wealth_assistant.sqlite3` | SQLite path |
| `WEALTH_ASSISTANT_NOTE_ID` | `default` | Active note id |
| `WEALTH_ASSISTANT_WORKER_POLL_MS` | `150` | Worker poll interval |
| `WEALTH_ASSISTANT_OFFLINE` | `1` | Offline flag on `/api/health` |

## Run

```bash
# Backend
cd backend
python3 -m venv .venv && source .venv/bin/activate   # or: pip install --user -r requirements.txt
pip install -r requirements.txt
mkdir -p data
python -m uvicorn app.main:app --reload --port 8000

# Frontend (separate terminal)
cd frontend
npm install
npm run dev
# open http://localhost:5174  (Notepad at /, Dashboard at /dashboard)
```

## Tests

From the repo root (with backend deps installed):

```bash
PYTHONPATH=backend pytest tests/test_parser.py -v
PYTHONPATH=backend pytest tests/test_categorizer.py -v
PYTHONPATH=backend pytest tests/test_aggregate.py -v
PYTHONPATH=backend pytest tests/test_store.py -v
PYTHONPATH=backend pytest tests/test_worker.py -v
PYTHONPATH=backend pytest tests/test_sim.py -v
PYTHONPATH=backend pytest tests/test_api.py -v
PYTHONPATH=backend pytest tests/test_sse.py -v
PYTHONPATH=backend pytest tests/test_e2e.py -v
```

Or all at once: `PYTHONPATH=backend pytest -v`. Fixtures under `tests/data/`. See [`docs/test_report.md`](docs/test_report.md).

## Docs index

| File | Contents |
|------|----------|
| [`docs/goal.md`](docs/goal.md) | Primary and slice goals; non-goals |
| [`docs/plan.md`](docs/plan.md) | Build plan, architecture, API surface |
| [`docs/status.md`](docs/status.md) | Live component status |
| [`docs/test_report.md`](docs/test_report.md) | One section per test-group run |
| [`docs/Issues.md`](docs/Issues.md) | Measured bottlenecks and limits |
