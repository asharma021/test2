Update: all 3 full loads on dev are now complete.
- iris_fet_trans_histories: 9.1M rows, ~5 min
- iris_trade_names_mv: 18.6M rows, ~7.5 min
- vw_operlrptcells: 27.99M rows, ~57 min (passed; EL_STATEMENT_TIMEOUT=3h added on prod_mirror as headroom for the dev DB's 60-min limit)
Next: confirm the two IRIS tables load incrementally in tonight's run, then repeat the full loads on test.
