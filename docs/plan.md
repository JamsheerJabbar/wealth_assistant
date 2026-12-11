# Wealth Assistant — first-slice build plan

## Goal

Ship an offline, internet-free cashflow slice: a notepad for typed ledger lines, a background worker that recomputes cashflow figures, and an interactive dashboard. No network at runtime.

## Defaults (configurable)

| Decision | Default |
|----------|---------|
| Currency | INR |
| Note format | Forgiving line-based: `2026-12-10 -45.50 groceries lulu`, `+5000 salary`, optional `#category` |
| Storage | SQLite with note versioning |
| Live updates | SSE from backend worker → UI |
| Categorizer | `Categorizer` interface; `RuleCategorizer` (keyword / regex / overrides) |

## Out of scope (later slices)

Goal extraction, feasibility, allocation, portfolio, document Q&A.

## Build order

1. **Scaffold** — React 19 + Vite frontend, FastAPI backend, offline config, `Categorizer` + rule tables.
2. **Note parser** — tolerant deterministic parser with per-line errors.
3. **Rule categorizer** — keyword/regex tables, user overrides, saved merchant overrides table, `uncategorized` fallback.
4. **SQLite store + worker** — versioned notes; recompute totals, inflow/outflow, category breakdown, last-7 / last-30 spend, monthly surplus; SSE.
5. **Notepad tab** — autosave, live parse feedback.
6. **Dashboard tab** — Recharts; filters; drill-down.
7. **Simulation** — seeded generator, injectable clock.
8. **Tests** — every I/O path; fixtures under `tests/data/`; E2E notepad→dashboard.

## Architecture sketch

```
.
├── docs/
├── frontend/
├── backend/
├── tests/
└── README.md
```

### Ports

- `ClockPort` — injectable now() for sim/tests
- `Categorizer` — categorize(description, merchant) → category + confidence; default `RuleCategorizer`
- `NoteStorePort` — versioned note CRUD (SQLite)

### Data flow

1. User types note → frontend autosaves `PUT /api/notes/{id}`
2. Store writes new version → worker wakes on change
3. Worker: parse lines → categorize → aggregate → write snapshot
4. Worker emits SSE `snapshot` events → Dashboard updates

## API surface (slice)

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/api/health` | Liveness |
| GET | `/api/config` | Currency, defaults |
| GET/PUT | `/api/notes/{id}` | Read/update note body |
| GET | `/api/notes/{id}/versions` | Version list |
| GET | `/api/snapshot` | Latest computed snapshot |
| GET | `/api/events` | SSE stream |
| POST | `/api/sim/seed` | Seed note from generator |
| GET | `/api/categories` | Category table + overrides |
| PUT | `/api/categories/overrides` | User category overrides |
| POST | `/api/parse` | Parse note text |
| POST | `/api/categorize` | Categorize one description |

## Completion notes

Defaults: currency INR (env-configurable), forgiving note lines, SQLite versioning, SSE live updates, `RuleCategorizer` behind `Categorizer`. See `status.md` and `test_report.md`.
