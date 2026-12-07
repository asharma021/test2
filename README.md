Hey Josh, good news first: the schedule fix worked. Both weekly mirrors ran just prod_mirror on their own.

The dev one (#73223) ran out of time at the 6-hour limit, though. It wasn’t the amount of data. A few tiny iris_xref tables (around 1,600 rows each) are taking about 6 minutes each to save. Pulling the data takes less than a second; it’s the merge step that’s slow. Looks like the upsert on operl_data_rpt_id isn’t using an index, so it scans the whole table each time.

For now I can either give prod_mirror a longer timeout or skip those iris_xref tables in the weekly mirror. Which do you prefer?

Also, the test mirror failed after 40 seconds (#73220). Probably the duplicate-table issue, since that fix is only in dev so far. OK to move dev → test?
