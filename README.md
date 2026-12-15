Hi Josh, Yves - quick update:

Dev daily run is set up and working
- New schedule runs every night at 9 PM: prod mirror -> dbt (ivv + permitmod) -> push to Oracle.
- Last night's run was all green in about 15 min. Oracle row counts match Postgres for all 7 permitmod tables.
- Mirror speed fix is in. The slow iris_xref merges went from minutes to under a second.
- Fixed the elementary report step that was failing on the runner.

Data warnings from dbt test (not blocking)
- 10 person_other_names rows with no person_details_id
- 184 application_package and 301 application_submission rows whose regulated_entity_id isn't in regulated_entity

Next
- Full-load iris_fet_trans_histories, then iris_trade_names_mv on dev, one at a time, then switch to incremental.
- Then repeat on test.
