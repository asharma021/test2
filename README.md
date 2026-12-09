Here are the Jira comments for all 12 tickets. Paste each one into its ticket.

IN PROGRESS

DI-4655, Informix (UCCX) extract/load to prod

Connection settings from Ben (host thqpipcc.ad.ttb.gov, server thqpipcc_uccx, port 1504, db_cra, user/password) are now in the EL env file. The loader's defaults already match the protocol and driver name. Next: confirm the IBM Informix ODBC driver is installed on the runner (HWPOAAPP05), then a verify-only connection test (row counts only, no load).

DI-4658, Schedule inputs and weekly mirror validation

Root cause found: the dev/test weekly mirror schedules used pipeline variables, but the CI now reads inputs, so prod_mirror never ran automatically. Josh updated both schedules to inputs (prod_mirror=true, extract_load_only=true). The mirror was also blocked by duplicate target tables in postgres tables.yml; fixed in MR !52. Dev: one-time full-refresh mirror done; the weekly run now starts prod_mirror automatically. Open items: the dev weekly run hit the 6h timeout (slow merge on the iris_xref tables, shared with Josh); test needs the promotion and a one-time full-refresh mirror.

DI-4668, E/L runbook and PS handoff

Runbook updated: source profiles (IVV / business_layer) and required settings, temporary prod exclusions, CI/CD variable troubleshooting, and the Oracle target load steps. Next: add the mirror schedule/inputs and full-refresh steps, contacts, then review with Josh and PS.
