Josh, I’ve updated MR !50 so the description matches the change. It’s only two CI edits:

A temporary skip of the 3 source: DEV groups (ITDS, CBMA claims, foreign producer) in the prod Postgres E&L. Prod has no SRC_PG_*_DEV settings, so they’d read the prod MyTTB DB instead, and the DEV foreign producer group writes the same 8 tables as the prod one.
The Oracle target settings for DI-4665. The dev run passed: 7 tables, 161,395 rows, 0 errors.
