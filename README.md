Hi Yves, Josh - quick update on two things:

1) Prod Postgres myttb_event_log (raw_myttb_ivv) duplicate key error is fixed. Source only had 1 row for that id, so it was a stale row in our target. Did a one-time full refresh and confirmed with an incremental. Last night's scheduled prod run passed (Oracle, Postgres, SQL Server green; only Informix still failing on the password).

2) Set up a monthly row-count audit in prod (DI-4661): counts source vs target for every table, no load. First run results:

- SQL Server: 24 tables, 1 small gap (timing).
- Postgres: 115 tables, 28 slightly under (timing, source changed after the 4 AM load), ~16 over.
- Oracle: 164 tables, 27 under, ~37 over.

"Over" means our tables have more rows than the source. This looks like source deletes or key issues not being handled by incremental loads. Biggest ones:
- iris_trade_names_mv: +6.78M (19.4M vs 12.6M)
- bappspectable_value: +770K
- bchckbox: +20K
- iris_fet_trans_histories: +13.8K
- myttb_foreign_producer: +3,978
- ~30 iris_xref_* tables: +25 to +2,248 each
Also vw_claims is 6,914 under, which looks bigger than normal timing.

Full reports are in the job artifacts (verify/*.json, pipeline #75240). Let me know how you'd like to handle these.
