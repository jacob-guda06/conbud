# ConBud

Offline-first convention companion for tracking upcoming cons, stall/booth hit lists,
workshop schedules (with overlap warnings), and con-day spending in integer centavos (`₱`).

## Status

Parked / scaffolded. Primary focus first: `ledger` -> `spend` -> **ConBud**.

## v1 Entities

- `cons`: `id`, `name`, `venue`, `starts_on`, `ends_on`, `budget_cents`, `notes`
- `stalls`: `id`, `con_id`, `code`, `name`, `priority` (`must` | `maybe`), `status` (`planned` | `visited` | `skipped`), `notes`
- `workshops`: `id`, `con_id`, `title`, `room`, `starts_at`, `ends_at`, `attended`
- `expenses`: `id`, `con_id`, `stall_id` (nullable), `amount_cents`, `category`, `note`, `spent_on`

## Deferred

- Official floor-map ingestion or scraping
- Multi-user accounts and real-time friend sync
- Route/queue optimization solvers
