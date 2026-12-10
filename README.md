Josh, Yves, the dev weekly mirror (job #211178) hit the 6h timeout, and the slow part was the iris_xref merges (around 6 min for only ~1,644 rows on some tables). I'm on the DevOps side and don't know these tables well, so I used Claude to go through the loader code and tables.yml. It found two issues. Here's what it found, with file references so you can check them:

1. Postgres merge can't use an index (common/target.py ~lines 630–660)

Incremental loads go into a staging table and then merge into the target in two steps:
DELETE FROM target t USING staging s WHERE t.<key> IS NOT DISTINCT FROM s.<key>
then INSERT INTO target SELECT * FROM staging
Postgres can't hash-join or use an index on IS NOT DISTINCT FROM, so it falls back to a nested loop that compares every staged row with every target row. On big targets that's millions of comparisons, even for a small batch.
Three things make it worse:
The staging table is created with LIKE, so it has no indexes.
It's never ANALYZEd, so the planner has no stats.
The key index on the target is created after the merge, not before.
The Oracle backend (oracle_target.py ~lines 837–869) already handles this: it does a plain = match first and only runs the NULL-safe match for rows where the key is NULL. The Postgres side never got that change.
This isn't limited to iris_xref. Any keyed table in the mirror pays this cost; iris_xref just has the largest targets.
Suggested fix (Josh):
Do the plain = delete first.
Run the NULL-safe delete only when staging actually has NULL keys.
Run ANALYZE on staging before the merge.

The results stay the same and it should be much faster. There's a draft, but I didn't want to touch loader code without you. There are no Postgres merge tests today, so we'd want to try it on dev first.

2. Line tables use the report key (src/extract_load/oracle/tables.yml)

The 36 iris_xref line tables use the &oper_rpt_incremental anchor, which sets unique_key: [operl_data_rpt_id]. That's the report ID, but each report has many lines.
In dbt, the grain for these tables is operl_data_rpt_id + comdty_catgry_id + operl_data_grp_id. It's marked provisional, severity warn, and tagged prototype.
With only the report ID as the key, the merge fans out and does more work. It can also replace a report's lines with only the lines in the latest batch, so lines could quietly go missing in the dev/test mirrors. Prod isn't affected because it uses delete_window for these tables.
Suggested fix (Yves / data owners): a separate anchor such as &oper_line_incremental with the 3-column key for those 36 tables, but only after confirming the grain. A quick check on one table:
select count(*), count(distinct (operl_data_rpt_id, comdty_catgry_id, operl_data_grp_id)) from raw_iris.iris_xref_dsp_storage;
If the two numbers match, the 3-column key is right.

Optional proof for #1 (plan only, changes nothing, rolled back):

begin;
create temp table s as select * from raw_iris.iris_xref_dsp_storage limit 1644;
analyze s;
explain delete from raw_iris.iris_xref_dsp_storage t using s where t.operl_data_rpt_id is not distinct from s.operl_data_rpt_id;
explain delete from raw_iris.iris_xref_dsp_storage t using s where t.operl_data_rpt_id = s.operl_data_rpt_id;
rollback;

The first should show a Nested Loop and the second a Hash Join.

Until the real fix is in: one option is to exclude the 36 iris_xref incremental tables from prod_mirror only (via DBT_EXCLUDE in .gitlab-ci.yml), so the weekly mirror stays under 6h. I haven't made that change. Do you want me to raise it, or would you rather go straight to the fixes above?

Let me know what you think. Happy to raise MRs for whichever parts you're OK with.
