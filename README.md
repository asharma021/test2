===== DI-4658: Schedule inputs and weekly mirror validation (In Progress) =====
Daily dev schedule (prod mirror -> dbt ivv/permitmod -> Oracle push) has run green 3 nights in a row. Oracle row counts match Postgres for all 7 permitmod tables.
Full loads on dev (one at a time, per plan):
- iris_fet_trans_histories: 9.1M rows, ~5 min, no errors
- iris_trade_names_mv: 18.6M rows, ~7.5 min, no errors
- vw_operlrptcells: failed at the dev DB's 60-min statement timeout (28M+ rows). Added an optional EL_STATEMENT_TIMEOUT (target connection only), set to 3h on prod_mirror only. Merged to development; rerun in progress.
Next: confirm the two IRIS tables load incrementally in tonight's run, confirm the vw_operlrptcells rerun, then repeat on test.

===== DI-4660: Retry with backoff and checkpointing (In Review) =====
E/L now retries connecting after a transient network error, with backoff (5s, 15s, 45s). After a failed table, a dropped connection is replaced, so later tables in the same run aren't affected. E/L jobs and oracle_target_load also retry up to twice on runner/infrastructure failures (not on script failures or timeouts).
Checkpointing already exists: incremental tables resume from their stored watermark, and a failed table keeps its previous watermark. Full-refresh tables reload completely on a rerun.
Branch gh-pull-aashish-el-retry, MR pending Josh's review. Follow-up: SQL Server/Informix connections aren't covered yet.

===== DI-4655: Informix (UCCX) extract/load to prod (In Progress - Blocked) =====
ODBC driver confirmed working on python-app05 (it reaches thqpipcc:1504). All 23 tables fail at login with error -951 "Incorrect password or user uccxhruser@HWPOAAPP05 is not known on the database server".
Blocked: needs the uccxhruser password checked in the shared env file, and the UCCX DBA to confirm the user may connect from HWPOAAPP05. Asked Ben.

===== DI-4668: E/L runbook and PS handoff (In Progress) =====
Items to add to the runbook from this week:
- Daily dev schedule (Development - daily mirror + permitmod, 9 PM ET) and its inputs
- Mirror merge speed fix; skip for tables missing in prod
- EL_STATEMENT_TIMEOUT (dev mirror long loads)
- Oracle client path (ORACLE_CLIENT_BIN_DIR) and thick mode setup
- Known issue: full refresh empties the dev table if the load fails mid-copy
- Known issue: jobs stuck "pending, no matching runners" = python-app05 runner offline (seen on 12/15 4 AM prod run)
Prod note: the 12/15 4 AM prod pipeline (#74182) did not run. All jobs were stuck "pending, no matching runners" for ~2 hours (runner offline). No data or code issue; incremental tables catch up on the next run. Asked Ben about server maintenance. Checking the 12/16 run.
