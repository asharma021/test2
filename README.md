Josh, the full dbt build ran in test (pipeline #72953) and is published to GitLab Pages:
https://office-of-analytics.pages.ad.ttb.gov/oa/oa-business-layer/test

It includes dbt docs, the Elementary report, and logs/artifacts for each step. I ran it with dbt_allow_failure so it completes and publishes even with failures: dbt_run and dbt_test finished with some model/test errors, and the ref-data refresh had 3 errors. I’ll pull together the list of failing models for the team.

CI note: on test, dbt_run only started after I manually played dbt_refresh_ref_data. Unplayed manual jobs currently skip the whole dbt build on test and scheduled runs. I have a small fix ready for test/dev if you’d like to review it.
