===== DI-4658 =====
Update: incremental run passed for the 2 IRIS tables (pipeline #74287): iris_fet_trans_histories 1,242 rows, iris_trade_names_mv 69,622 rows, 0 errors. Dev part complete.
Follow-ups:
- The incremental merge into dev is slow (~20 min per table, almost all in the merge step). Looking into it.
- iris_trade_names_mv: 69,622 new rows replaced 136,796 existing rows, so the key (indsty_mbr_id, trade_name_id, trade_name_add_date) looks non-unique. Asked Josh/Yves to confirm the key.
- vw_operlrptcells is full-refresh only (~1 hour per load). Asked Josh whether to keep it out of the nightly run.
Next: repeat on test.

===== DI-4660 =====
Update: merged to development and tested. The daily schedule run on the merged code (#74286) passed fully green, and the incremental mirror run (#74287) passed. Sent Josh a summary to review the cli.py part before promotion to test/prod. Moving to In Review.
