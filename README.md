DI-4667: Dev → test → prod promotion (PS handoff doc)

Promotion guide completed and added to the repo as docs/PROMOTION_GUIDE.md (MR gh-pull-aashish-handoff-docs → development). Covers the dev → test → prod MR flow, approval rules per target branch, protected branch settings, pre-prod checklist and steps if a prod run fails. Ready for Yves's review; will close once the MR is approved and merged.

DI-4668: E/L runbook and PS handoff

E/L runbook completed and added to the repo as docs/EL_RUNBOOK.md (same MR as DI-4667, into development). Covers pipeline overview and schedules, promotion flow and approvals, pipeline inputs and common recipes, troubleshooting for known issues, open items and contacts. Ready for Yves's review; will close once the MR is approved and merged.

DI-4661: Post-load row-count validation and monthly audit

Monthly row-count audit set up in prod: "Production - monthly row-count audit", 1st of the month after the 4 AM load, extract_load_only + el_verify_only (counts only, no data loaded). The job fails when any table has fewer rows than the source; tables with more rows are listed in the report. Reports are saved as job artifacts (verify/*.json).

First run (pipeline #75240):
- SQL Server: 24 tables, 1 under (timing), 0 over.
- Postgres: 115 tables, 28 under (timing), ~16 over (e.g. myttb_foreign_producer +3,978, myttb_auth_verified +1,381, arr_entity +1,172).
- Oracle: 164 tables, 27 under, ~37 over (e.g. iris_trade_names_mv +6.78M, bappspectable_value +770K, bchckbox +20K, iris_fet_trans_histories +13.8K, ~30 iris_xref_* tables). vw_claims -6,914 under.
- Informix: not covered yet (DI-4655).

"Over" tables point to source deletes or key issues not handled by incremental loads. Shared with Yves and Josh for next steps. Will close after Yves approves.

Also fixed: prod Postgres myttb_event_log (raw_myttb_ivv) duplicate key error. Source had 1 row for that id, so the problem was a stale row in our target. Did a full refresh and confirmed with an incremental; the next scheduled prod run passed.

DI-4655: Informix (UCCX) extract/load to prod

Env file updated with Informix host/port/server (thqpipcc.ad.ttb.gov / 1504 / thqpipcc_uccx) and the uccxhruser credentials (updated Friday). The Sunday scheduled prod run now reaches the Informix server, but login still fails for all 23 tables: -951 "Incorrect password or user uccxhruser@HWPOAAPP05.ad.ttb.gov is not known on the database server". Asked Ben to confirm the password and that uccxhruser is allowed to connect from HWPOAAPP05. Blocked until then.
