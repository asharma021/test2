
Mirror on upstream cursor (updated with development) and skip tables missing in prod

## What & why

Josh's mirror changes (7e0545b2), updated with the latest development, plus one addition he asked for.

**From Josh's commit (unchanged in behaviour):**
- The mirror now uses each table's upstream cursor instead of `_loaded_at`, so direct loads and the mirror can share a dev/test table without a `--full-refresh`.
- A failed run no longer overwrites the stored cursor settings or watermark.
- `EL_LOCK_TIMEOUT` (default 10min), lock-holder logging before full-copy drops, a faster dependent-view lookup, and a per-table source rollback.
- New ADR for the mirror cursor change.

**Updates in this MR:**
- Merged development and ported the state handling onto TargetBackend. `write_failure_state` now has both a PostgreSQL and an Oracle implementation.
- Renumbered the mirror ADR to 0014 (0013 is already taken) and moved MR_DESCRIPTION.md into this description.
- prod_mirror now skips tables that don't exist in prod yet, with one warning, instead of failing them. Skipped tables get no failed state row and don't affect the exit code. The upstream prod loads still fail on a missing source table.

## Type of change
- [x] Extract/load (`src/extract_load/`)

## Data impact
- **Affects:** mirrored `raw_*` tables in dev/test. No dbt model changes.
- **Prod behaviour change:** `EL_LOCK_TIMEOUT` also applies to the prod extract/loads. A table blocked on a lock for more than 10 minutes now fails instead of waiting. Set `EL_LOCK_TIMEOUT=` (empty) to disable it.
- **First mirror run after merge:**
  - expect one "re-seeded from the target" warning per incremental table
  - expect a longer run (one-time cursor scan + new cursor indexes)
- **Tradeoff:** prod corrections that don't move the business cursor reach dev/test only through a mirror full refresh (see ADR 0014).

## How to test on dev
After merging into development, run the pipeline on development with:
`prod_mirror=true`, `extract_load_only=true`, `dbt_load_mode=incremental`

Check:
- The log shows "Skipping N table(s) not present in prod".
- There are no "relation does not exist" failures.
- Re-seed warnings appear on the first run only.
- Compare the run time with #211178.

## Checks
- py_compile passes. ruff/pyright were not run locally; CI covers them.
- Not yet run against a database.
