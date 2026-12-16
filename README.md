Promote development to test: mirror fixes, E/L retry, statement timeout, Oracle client path

## What & why

Promotes tested development changes to test, ahead of production:

- **Mirror:** faster merge (equality delete first, NULL-safe pass only when needed), skip tables missing in prod, upstream business cursor for incremental loads (ADR 0014).
- **E/L retry (DI-4660):** connect retry with backoff (5s/15s/45s) on transient network errors; a dropped connection is replaced so later tables in the run aren't affected; E/L jobs and oracle_target_load retry up to twice on runner/infrastructure failures.
- **EL_STATEMENT_TIMEOUT:** optional target-session statement timeout, set to 3h on prod_mirror only, for long mirror loads (e.g. vw_operlrptcells, 28M rows).
- **Oracle client path:** oracle_extract_load now sets ORACLE_CLIENT_BIN_DIR to the runner's server path as a CI variable (per Yves), so the shared env file (AVD path) can't override it. Fixes the 12/16 prod Oracle failure (all 163 tables).
- **elementary_report:** PowerShell stderr handling fix.
- Also includes other work already merged to development since the last promotion.

## Type of change

- [ ] dbt models / macros / tests / seeds
- [x] Extract/load (`src/extract_load/`, `tables.yml`)
- [x] CI/CD, tooling, or developer setup
- [ ] Reference Data Update
- [ ] Documentation only

## Data impact

- Models / sources affected: raw mirror tables (raw_iris, raw_bl_legacy, raw_myttb_ivv), Oracle source loads. No dbt model changes from these items.
- Needs a full refresh after merge (`dbt_load_mode=full` pipeline input)? No for normal runs. On test, the 3 large tables (iris_fet_trans_histories, iris_trade_names_mv, vw_operlrptcells) will be full-loaded one at a time, same as dev.
- Grain, key, or column renames that affect downstream consumers (Tableau, parity models)? No.
- Validated on development:
  - Daily dev schedule (mirror -> dbt ivv/permitmod -> Oracle push) green on multiple nights, Oracle counts match Postgres for all 7 permitmod tables
  - Full loads: iris_fet_trans_histories 9.1M rows, iris_trade_names_mv 18.6M rows, vw_operlrptcells 27.99M rows
  - Incremental run (#74287): 1,242 + 69,622 rows, 0 errors
  - Schedule run on the merged retry code (#74286): fully green

## Checklist

- [ ] `uv run pre-commit run` passes (file hygiene, ruff, ty, SQLFluff, dbt parse, lock guards) - relying on MR pipeline checks
- [ ] `uv run pyright` passes (Python changes; not a pre-commit hook) - relying on MR pipeline checks
- [ ] `uv run bl evaluate` reviewed (new dbt models / DAG changes) - N/A, no dbt model changes
- [ ] New or changed models, macros, and columns are documented in YAML, with tests - N/A
- [ ] Column names follow the abbreviation standards (`seed_abbreviation_standards.csv`) - N/A
- [x] README / reference docs / onboarding decks assessed and updated where needed (README + extract_load.env.example updated for EL_STATEMENT_TIMEOUT)
- [x] A significant architectural or tooling decision has an ADR in `docs/adr/` (ADR 0014 for the mirror cursor change)
