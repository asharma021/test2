Temporarily skip source: DEV table groups in prod Postgres E&L; add Oracle target settings (DI-4665)

## What & why

Two small `.gitlab-ci.yml` changes. No `tables.yml` change, nothing else.

1. **Temporary skip of the `source: DEV` groups in prod Postgres E&L.**
   `postgres_extract_load` (runs in prod only) now also skips the 3 groups in
   `postgres/tables.yml` that read from the DEV database: `tag:itds`, `tag:cbma_claims`,
   `tag:foreignproducer` (57 tables). The 3 workflows792026 tables stay skipped as before.
   Why:
   - The prod EL env file has no `SRC_PG_*_DEV` settings, so in prod these groups fall back
     to the prod MyTTB connection and read the wrong database or fail (and Postgres E&L
     failures now fail the pipeline).
   - The DEV foreignproducer group writes the same 8 tables as the existing prod
     foreignproducer group, so one would overwrite the other.
   To load these DEV tables into prod (and then mirror down), remove this skip once the DEV
   source settings are added for prod and the foreignproducer overlap is resolved.

2. **Oracle target settings (DI-4665).** `oracle_target_load` (development-only) sets
   `EL_ORACLE_TEXT_TYPE='VARCHAR2(4000 CHAR)'` and `ORACLE_CLIENT_BIN_DIR` (Oracle client on
   python-app05). Verified on development, job #209232: 7 tables, 161,395 rows, 0 errors.
   Still inactive unless `EL_ORACLE_TARGET_ENABLED=true`; never created on test or prod.

Jira: DI-4665

## Type of change

- [ ] dbt models / macros / tests / seeds
- [ ] Extract/load (`src/extract_load/`, `tables.yml`)
- [x] CI/CD, tooling, or developer setup
- [ ] Reference Data Update
- [ ] Documentation only

## Data impact

- Models / sources affected: none in test or dev. In prod, the 3 `source: DEV` groups and the
  3 workflows792026 tables are not loaded until the skip is removed.
- Needs a full refresh after merge (`dbt_load_mode=full`)? no
- Grain, key, or column renames that affect downstream consumers? no
- Queries run to validate: none (CI only). Oracle target job verified on development,
  job #209232: 7 tables, 161,395 rows, 0 errors.

## Checklist

- [ ] `uv run pre-commit run` passes: not run (CI-only YAML change; YAML validated)
- [ ] `uv run pyright` passes: N/A, no Python changes
- [ ] `uv run bl evaluate` reviewed: N/A, no dbt model changes
