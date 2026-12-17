Hi Josh - update on test:

- Dev -> test promotion is merged (thanks for approving).
- Last night's full prod mirror into test hit GitLab's 6-hour job limit. Test was far behind, so all ~378 tables had to catch up in one run. Everything before iris_trade_names_mv loaded fine; it stopped partway through that table.
- Now (same approach as dev): full-loading the 3 big tables one at a time. iris_trade_names_mv is running now (pipeline #74586), then iris_fet_trans_histories, then vw_operlrptcells (~1 hour).
- After that: the rest of the mirror incrementally, then dbt ivv/permitmod on test.
- Once dbt is green on test, I'll send results and ask for your OK on test -> production. That also brings the Oracle path fix to prod.

On the PS config changes: agreed, we shouldn't promote all of dev just for that. One option is a small branch off production with only their tables.yml change, MR straight into production, then merge production back into test and dev so nothing drifts. Happy to walk through it in tomorrow's call.
