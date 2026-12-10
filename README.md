Hi Josh, thanks for sharing this. I reviewed it from the pipeline side, and the changes look good. A few notes before we test:

Prod jobs: the new 10-minute lock timeout also applies to the prod extract/load jobs. If a table is blocked longer than that, the prod pipeline will now fail instead of waiting. Just want to confirm that's intended.
First run: the first mirror after this change will take longer than usual. I'd suggest running that one manually so it doesn't hit the 6-hour limit.
Missing tables: the test mirror (#212512) had 49 tables that don't exist in prod yet, mostly Informix. I'll keep those excluded for now.
Testing: the mirror only runs on development/test, so this will need to be merged into development first. The branch is a bit behind development, so it'll need to be updated before merging.

Once it's in development, I'll run it on dev and share the results.
