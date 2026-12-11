
Hi Josh, quick update on the dev mirror.

Why it was running past 6 hours
The iris_xref tables were very slow to update. Each one only had a few hundred to a couple thousand new rows, but saving them took 5–18 minutes per table, about 3+ hours for all 36. The reason: to replace old rows with new ones, the loader was matching them in a way Postgres can't use an index for, so it compared every new row against every existing row in the table. Bigger table = slower, every week.

What I changed last night (one small change, merged to development)
I changed how it matches rows to a normal "id = id" match, which Postgres can do fast. The Oracle loader already works this way. The result is the same; only the speed changed. It only affects the dev/test mirror, not prod loads.

Results from last night's run

Finished in 4h 50m (the previous run hit the 6h limit and failed)
iris_xref tables now save in under 1 second each (e.g. beer_materials went from 18 minutes to 0.1 seconds)
Your change worked too: 98 tables that aren't in prod yet were skipped cleanly instead of failing

3 tables still failed, all with "statement timeout" (the database stopped a query that ran too long):

vw_operlrptcells: a very large table that takes about an hour to copy into dev, and dev seems to have a ~60 min limit. It failed the same way last week, so it's not new.
iris_fet_trans_histories and iris_trade_names_mv: stopped at ~45 min while reading from prod. This was their first run using the new date column (moded_date), so reading by that column from prod may be slow. Could you take a look at these two since they're related to the cursor change?

MR link: [link]. Easy to revert if you'd like a different approach.
