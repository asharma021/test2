Sorry for the late reply, I lost my internet connection.

@Yves: yes, I’ll add VW_FACT_SOT_FST_RETURNS back to the Oracle E&L and send the MR.

@Josh: Yves is right, everything else is running apart from the tables.yml updates Umair will do Monday. On dbt: the full build has run in dev (Umair’s PermitMod models and the ref data built), but not in test yet. On test and on the scheduled runs, dbt_run waits on manual jobs (prod_mirror / dbt_refresh_ref_data), so it gets skipped unless someone triggers it. I can run a full test pipeline today, with the dbt build included, so you can evaluate it. I’d also like to propose a small CI fix so scheduled runs aren’t blocked by those manual jobs.
