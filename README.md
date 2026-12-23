Monthly row-count audit set up in prod.

Schedule: "Production - monthly row-count audit", 1st of the month, 8 AM ET (after the 4 AM load). Inputs: extract_load_only + el_verify_only (counts only, no data loaded). The job fails when any table has fewer rows than the source. Tables with more rows are listed in the report. Reports are saved as job artifacts (verify/*.json).

First run (pipeline #75240):
- SQL Server: 24 tables, 1 under (issues -4, timing), 0 over.
- Postgres: 115 tables, 28 under (small, timing), ~16 over (e.g. myttb_foreign_producer +3,978, myttb_auth_verified +1,381, arr_entity +1,172).
- Oracle: 164 tables, 27 under, ~37 over (e.g. iris_trade_names_mv +6.78M, bappspectable_value +770K, bchckbox +20K, iris_fet_trans_histories +13.8K, ~30 iris_xref_* tables). vw_claims -6,914 under.
- Informix: not covered yet (login issue, DI-4655).

"Over" tables point to source deletes or key issues not handled by incremental loads. Shared with Yves and Josh for next steps.

Also fixed: prod Postgres myttb_event_log (raw_myttb_ivv) duplicate key error. Source had 1 row for that id, so the problem was a stale row in our target. Did a full refresh and confirmed with an incremental. The next scheduled prod run (#75134) passed.
