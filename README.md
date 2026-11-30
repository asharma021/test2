Thanks Josh, appreciate you approving it for now.

To summarize what I found, so we can pick it up tomorrow:

ITDS: the ITDS group near the top of tables.yml is commented out, but there’s a second, active group further down with source: DEV (itdsdata → raw_itds).
cbma_claims: the claims commit changed it to source: DEV and commented out the original prod claims group.
foreignproducer: there’s a new source: DEV group, and it writes the same tables as the existing prod foreignproducer group.
All three came in with Umair’s recent commits (70b8257 for ITDS, 99b85c6 for claims, 16e9915 for foreign producer), so it looks like DEV testing that carried over, as you said.

Plan once we confirm tomorrow:

Umair updates tables.yml: remove the dev ITDS group, and point cbma_claims and foreignproducer at prod, replacing the earlier entries.
I remove the tag exclusion from the prod Postgres job, so only the 3 workflows792026 tables stay skipped.
Promote to prod and confirm on the next 4 AM run.

I’ll merge !50 to test after your approval and hold the prod promotion until we talk. Have a good evening!
