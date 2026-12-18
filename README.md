Promote test to production: Oracle client path fix, E/L retry, mirror fixes

## What & why

Promotes tested changes from test to production.

**Main fix (urgent):** Prod oracle_extract_load has failed every day since 12/16. All 163 tables failed because ORACLE_CLIENT_BIN_DIR came from the shared env file, which holds the AVD path (C:\Program Files\Oracle\instantclient_23_26). That path doesn't exist on the Python server.
- Before: the Oracle job read the client path only from the shared env file.
- Now: oracle_extract_load sets the server path (D:\Oracle\product\21.0.0\client_1\bin) as a CI variable, which always overrides the env file. The shared env file keeps the AVD path for developers (per Yves).

**Also included (already tested on dev and test):**
- **E/L retry (DI-4660):** Before, one network blip failed every remaining table in the run. Now connections retry with backoff (5s/15s/45s), a dropped connection is replaced, and E/L jobs retry up to twice on runner/infrastructure failures.
- **Faster incremental merge:** Before, key-based merges used a slow NULL-safe delete on every row (minutes per table). Now an equality delete runs first, with the NULL-safe pass only when needed (under a second).
- **Failure state:** A failed table now keeps its stored watermark, so the next run resumes correctly.
- **Mirror only (not used in prod):** upstream cursor for incremental loads (ADR 0014), skip tables missing in prod, EL_STATEMENT_TIMEOUT=3h on prod_mirror.
- **elementary_report:** PowerShell stderr handling fix.

## Type of change

- [ ] dbt models / macros / tests / seeds
- [x] Extract/load (`src/extract_load/`, `tables.yml`)
- [x] CI/CD, tooling, or developer setup
- [ ] Reference Data Update
- [ ] Documentation only

## Data impact

- Models / sources affected: prod raw loads (Oracle, SQL Server, Postgres). No dbt model changes from these items.
- Needs a full refresh after merge (`dbt_load_mode=full` pipeline input)? No. The next 4 AM run loads Oracle normally; incremental tables catch up from their stored watermarks.
- Grain, key, or column renames that affect downstream consumers (Tableau, parity models)? No.
- Validated on test:
  - Prod mirror into test: 277 tables, 0 errors, 122M rows
  - Large tables full-loaded: iris_trade_names_mv 18.6M, iris_fet_trans_histories 9.1M, vw_operlrptcells 28M
  - dbt ivv/permitmod (#74659): dbt_run green, dbt_test PASS=203 WARN=3 ERROR=0 (3 known data warnings)

## Checklist

- [ ] `uv run pre-commit run` passes - relying on MR pipeline checks
- [ ] `uv run pyright` passes - relying on MR pipeline checks
- [ ] `uv run bl evaluate` reviewed - N/A, no dbt model changes
- [ ] New or changed models, macros, and columns are documented in YAML, with tests - N/A
- [ ] Column names follow the abbreviation standards - N/A
- [x] README / reference docs updated where needed (EL_STATEMENT_TIMEOUT in README and extract_load.env.example)
- [x] A significant architectural or tooling decision has an ADR in `docs/adr/` (ADR 0014)
