# Wealth Assistant — bottlenecks and scalability constraints

Filled from measured/observed behavior in the standalone checkout.

## Worker recompute cost vs note size

Earlier measurements (same code path) on seeded fixtures:

| Fixture | Lines | Bytes | Parse avg | Full recompute avg |
|---------|------:|------:|----------:|-------------------:|
| `sample_note.txt` | 10 | 251 | ~0.03 ms | ~0.6 ms |
| `ledger_small.txt` | 17 | 560 | ~0.07 ms | ~0.7 ms |
| `ledger_medium.txt` | 93 | 2978 | ~0.4 ms | ~1.5 ms |
| `ledger_large.txt` | 238 | 7719 | ~1.2 ms | ~4.7 ms |

Recompute is roughly linear in note size for this range. No incremental/diff recompute yet.

## SQLite

- Single-file store with `RLock`; fine for one local user.
- Every note change inserts a full-body row into `note_versions` — history grows with note size × edits.
- Snapshots store the full `transactions` array as JSON; large ledgers amplify SSE message size.

## SSE fan-out

- In-process hub with bounded queues (32); overflow drops oldest event per subscriber (latest-wins).
- Snapshot events include the full payload (all transactions).

## Parser edge cases

- Bare numbers default to **outflow**.
- Amount regex allows at most 2 decimal places.
- Invalid calendar dates are rejected.
- A lone `#tag` is an error; `# comment` (hash + space) is skipped.
- Merchant is the last description token; multi-word merchants are not supported.

## Frontend

- Production JS chunk ~723 kB mainly from Recharts; code-splitting the dashboard route would help.
- Autosave (~450 ms debounce) triggers a full PUT + recompute.

## Environment

- Prefer `python3 -m venv` when available; otherwise `pip install --user -r backend/requirements.txt`.
