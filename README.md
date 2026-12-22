# E/L runbook and PS handoff

_Last updated: 2026-12-22_

## Overview

One GitLab pipeline (`oa-business-layer`) runs all extract/load (E/L) in production. It pulls from Oracle, Postgres (MyTTB and IVV), SQL Server and Informix into the prod Postgres database `oablmsdb`. Dev and test get their data from prod through the `prod_mirror` job.

- **Runner:** Windows PowerShell runner on HWPOAAPP05 (tag `python-app05`)
- **Job timeout:** 6 hours (project setting, keep as is)
- **Shared settings file:** `\\thqpcelerra01\ttb_common\_OA_Data_Sharing\OA\dbt_dev_env\extract_load.env`. CI job variables override it.

| Schedule | Branch | Time (Eastern) | What it does |
| --- | --- | --- | --- |
| Production - daily incremental build | production | 4:00 AM | E/L only (all sources), incremental |
| Development - daily mirror + permitmod | development | 9:00 PM | Mirror from prod + Permit Mod dbt build and tests |
| Test - daily mirror + Permitmod | test | 10:00 PM | Mirror from prod + Permit Mod dbt build and tests |
| Weekly prod mirror (dev, test) | development / test | Weekly | Full mirror; currently hits the 6h limit (open item) |

## Promotion flow and approvals

All changes go feature branch → development → test → production, each step through a merge request. Nobody pushes directly to the protected branches.

1. Create a branch from development, make the change, open an MR into **development**.
2. After it runs clean on dev, open an MR **development → test** and check the test nightly.
3. Open an MR **test → production**. It needs approval before merge.

| Target branch | Approvers | Approvals needed |
| --- | --- | --- |
| production | Small approver list (set with Josh) | 1 |
| test | Wider list incl. Umair, Diana, Daniel | 1 |
| development | Josh, George, Ben, Aashish | 1 |

- Approvals use **MR approval rules per target branch** (Settings → Merge requests), not CODEOWNERS. Code owner approval is turned off.
- **Recommended:** on the production protected branch, set "Allowed to merge" to the approvers (currently Instance admins) and keep "Allowed to push" as No one.
- `tables.yml` changes need developer approval (Umair owns the loader configs).
- A test → production MR can carry other people's work (dbt models, macros). That is fine as long as the prod pipeline stays E/L only.

## Running pipelines

Use **Build → Pipelines → Run pipeline**. **Pick the branch first:** switching the branch resets every input to its default.

| Input | What it does |
| --- | --- |
| `dbt_load_mode` | `incremental` (default) or `full` (drops and reloads) |
| `extract_load_only` | E/L stage only, no dbt build |
| `skip_extract_load` / `skip_diagnostics` / `skip_tests` | Skip that stage |
| `dbt_allow_failure` | Failing dbt run/test shows as a warning |
| `prod_mirror` | Run the mirror automatically on dev/test |
| `el_verify_only` | Row-count audit only, no load (pair with `extract_load_only`) |
| `dbt_select` / `dbt_exclude` | Filter tables (E/L) and models (dbt). Space = OR, comma = AND |
| `refresh_ref_data` | Rebuild Quest RDM reference data first |

### Common recipes

1. **Reload one table in prod:** branch `production`, `dbt_load_mode` = full, `extract_load_only` = true, `skip_diagnostics` = true, `skip_tests` = true, `prod_mirror` = false, `refresh_ref_data` = false, `dbt_select` = table name. Then run again with `incremental` to confirm.
   > **Warning:** never leave `dbt_select` empty with `full` — that reloads every prod table.
2. **Mirror dev/test without the big tables:** `prod_mirror` = true, incremental, `dbt_exclude` = `iris_trade_names_mv iris_fet_trans_histories vw_operlrptcells`. Full-load those three in separate runs.
3. **Permit Mod build on a fresh environment:** `dbt_select` = `tag:ivv +tag:permitmod`. The `+` builds staging parents (`fact_submissions` needs `stg_submsn_wrkflw_status`).
4. **Row-count check only:** `extract_load_only` = true + `el_verify_only` = true.

**Expected noise:** when `dbt_select` names one table, the other E/L jobs (Oracle, SQL Server, Informix) fail with "No mappings matched selection". That is harmless.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `duplicate key value violates unique constraint` on an incremental table (e.g. `myttb_event_log`) | Source is fine. An updated row's old copy sits outside the `delete_window`, so the reload collides with it | Full refresh that table, then confirm with an incremental. Long term: merge on the primary key |
| Oracle fails on every table in prod | `ORACLE_CLIENT_BIN_DIR` taken from the shared env file (AVD path) | CI variable on `oracle_extract_load`: `D:\Oracle\product\21.0.0\client_1\bin`. Without it the loader silently falls back to thin mode |
| Large view hits the statement timeout (e.g. `vw_operlrptcells`) | Default 60 min Postgres `statement_timeout` | `EL_STATEMENT_TIMEOUT: "3h"` is set for `prod_mirror` |
| `No module named 'dbt'` or `latest.json` missing | Corrupt `.venv` in a runner build folder (`D:\GitLab-Runner\builds\bRmGe-Fah\0`, `1` or `2`) | Retry with `GIT_CLEAN_FLAGS=-ffdx`, clear runner caches; if it persists, have Ben rename that folder's `.venv` |
| Scheduled run never starts, "no matching runners" | Runner service down after server patching | Ask Ben to start the GitLab Runner on HWPOAAPP05 |
| Job "failed" at 6h with "handle is invalid" | GitLab could not kill the process | The load may still have finished; check the target tables before rerunning |
| Connection drops (DPY-4011, ORA-12537, ORA-12170, ORA-12541) | Transient network | Built-in retry: 3 tries (5s, 15s, 45s), and the job retries up to 2 times on runner failures |
| `fact_submissions`: relation `stg_submsn_wrkflw_status` does not exist | Staging parents not built | Use `tag:ivv +tag:permitmod` |
| Informix login error -951 | Service account password | With Ben (open) |

## Open items

- [ ] Informix (DI-4655): service account password, with Ben
- [ ] Weekly dev/test prod mirror schedules hit the 6h limit: keep, split or drop (Josh)
- [ ] `myttb_event_log` and similar tables: move to merge on primary key so updated rows can't collide (Umair)
- [ ] `iris_trade_names_mv`: key may not be unique; incremental merges are slow (about 20 min per IRIS table)
- [ ] Add Patrick's Permit Mod DQ tests to the dev/test schedules once the `checks` / `dbt/tests` folder change lands
- [ ] Add the Permit Mod dbt step to the prod schedule (DI-4664)
- [ ] Fix `elementary_report` failing on test (allowed to fail)
- [ ] Delete the renamed `bakvenv` folder on the runner
- [ ] Data warnings: 104 `application_package` and 301 `application_submission` rows with an unknown `regulated_entity_id`; `person_other_names` rows with no `person_details_id`

## Contacts

| Person | Area |
| --- | --- |
| Josh | Assistant Director, approvals, schedules |
| Yves | Lead |
| Ben (Lloyd B. Rivers) | Database and runner server |
| Umair | `tables.yml` and loader configs |
| Patrick | ETL, Permit Mod DQ tests |
| Aashish Sharma | CI/CD pipeline and E/L |
