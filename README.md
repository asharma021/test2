
===== DI-4660: Retry with backoff and checkpointing -> Done =====
Promoted to production via MR !72. Prod daily run (#74911) completed with the new code: Oracle extract/load 164 tables, 0 errors, 153.8M rows. Dev and test daily schedules also green. Follow-up (separate): SQL Server/Informix connections not covered by connect retry yet.

===== DI-4653: Oracle extract/load to prod (comment only, already Done) =====
Prod Oracle fix confirmed: scheduled prod run #74911 loaded 164 tables, 0 errors, 153.8M rows, using the server Oracle client path set in CI (D:\Oracle\product\21.0.0\client_1\bin).

===== DI-4658: Schedule inputs and mirror validation =====
Update: Test nightly schedule (Test - daily mirror + permitmod, 10 PM ET) is running green (#74887: mirror, dbt_run, dbt_test passed). Dev nightly also green.
Remaining: add Patrick's permitmod DQ tests to the dev/test schedules once his checks/dbt/tests permitmod folder change is merged.
Note: the weekly prod mirror schedules for dev/test (#74877, #74874) hit the 6h limit; reviewing with Josh whether they're still needed now that daily schedules run.
