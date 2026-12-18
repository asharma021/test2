Hi Umair - FYI, in today's prod run, raw_myttb_ivv.myttb_event_log (workflows.event_log, IVV) failed with:
duplicate key value violates unique constraint "event_log_pkey" - Key (id)=(843814) already exists.

It's loading incrementally (delete_window on last_modified_date >= 2026-12-13). The other 114 Postgres tables loaded fine. Can you take a look?
