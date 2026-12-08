Hi Umair, welcome back! Quick briefing on tables.yml changes while you were out (Josh and Yves approved them):

1. What I changed (MR !52, dev only so far)
The prod mirror refuses to run if the same target table is defined twice, and it was blocked by 9 duplicates. So I commented out (nothing deleted, index specs kept):

the permit_application address_details entry, which wrote to the same table as the imdata one (kept imdata);
8 entries in the source: DEV foreignproducer group that write the same tables as the prod foreignproducer group.

2. Temporary CI skip in prod
The prod Postgres job skips tag:itds tag:cbma_claims tag:foreignproducer and the 3 workflows792026 tables, because prod has no DEV source settings.

3. What Josh would like you to update in tables.yml

ITDS, cbma_claims, foreignproducer: point them to the prod source, replacing the earlier entries, instead of separate source: DEV groups.
Naming: give tables from different schemas their own names (e.g. a schema prefix), so address_details from permit_application and from imdata don’t collide. Check the index names are unique too.
workflows792026: the 3 tables fail with “does not exist” in the IVV source. Can you check the right schema/database?
Rule going forward: no two entries can write the same target table, or the mirror stops.
