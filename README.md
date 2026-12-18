Test environment complete:
- Full loads on test: iris_trade_names_mv 18.6M, iris_fet_trans_histories 9.1M, vw_operlrptcells 28M (~68 min; EL_STATEMENT_TIMEOUT=3h confirmed working).
- Prod mirror into test: 277 tables, 0 errors, 122M rows, 2h27m.
- dbt ivv/permitmod on test (#74659): dbt_run green, dbt_test PASS=203 WARN=3 ERROR=0.
- Selector changed to tag:ivv +tag:permitmod so staging parents build on a fresh env.
Next: Josh approval for test -> production promotion.
