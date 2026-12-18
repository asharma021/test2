===== DI-4658: Schedule inputs and weekly mirror validation =====
Update 12/18: Test validated.
- Big tables full-loaded on test: iris_trade_names_mv 18.6M, iris_fet_trans_histories 9.1M, vw_operlrptcells 28M (~68 min; EL_STATEMENT_TIMEOUT=3h confirmed).
- Prod mirror into test: 277 tables, 0 errors, 122M rows, 2h27m.
- dbt on test (#74659): dbt_run green, dbt_test PASS=203 WARN=3 ERROR=0 (3 known data warnings).
- Selector changed to tag:ivv +tag:permitmod so staging parents build on a fresh environment.
Next: add a nightly permitmod schedule on test (per Josh) and update the dev schedule selector.

===== DI-4660: Retry with backoff and checkpointing =====
Update 12/18: Promoted to production via MR !72 (test -> production, approved and merged). Confirming with the prod Oracle rerun; will move to Done once green.

===== DI-4653: Oracle extract/load to prod =====
Update 12/18: Prod Oracle failed daily since 12/16 because ORACLE_CLIENT_BIN_DIR in the shared env file points to the AVD path. Fix: oracle_extract_load now sets the server path (D:\Oracle\product\21.0.0\client_1\bin) as a CI variable, overriding the env file; the shared file keeps the AVD path for developers (per Yves). Promoted to production via MR !72. Rerunning Oracle on prod to confirm all 163 tables load.

===== DI-4655: Informix (UCCX) extract/load to prod =====
Update 12/18: Still blocked on login error -951 for uccxhruser@HWPOAAPP05. Ben is checking the password with the UCCX DBA.

===== DI-4668: E/L runbook and PS handoff =====
Update 12/18: Adding to runbook:
- Merge approvals now use MR approval rules per target branch (production, test, development) instead of CODEOWNERS (set up with Josh as vacation cover). Production stays the most restricted; 1 approval required.
- Promotion flow: feature branch -> development -> test -> production. PS/Umair config changes (tables.yml) go to dev first, then get promoted.
- Oracle client path: AVD path in the shared env file; server path set in CI.
- Runner issue: a broken .venv in a second build folder caused "No module named dbt"; fixed by renaming the folder (Ben). Retrying the job also works.
- Fresh environments need tag:ivv +tag:permitmod for the dbt selection.
