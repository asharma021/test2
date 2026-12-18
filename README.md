Hi Josh - test is ready:

- Big tables full-loaded on test, one at a time: iris_trade_names_mv (18.6M rows), iris_fet_trans_histories (9.1M), vw_operlrptcells (28M, ~68 min, so the 3h timeout setting worked).
- Rest of the prod mirror into test: 277 tables, 0 errors, 122M rows, 2h27m.
- dbt ivv/permitmod on test (#74659): dbt_run green, dbt_test PASS=203 WARN=3 ERROR=0.

The 3 warnings are known data issues (same as dev), not pipeline problems:
- 104 application_package rows with a regulated_entity_id not in regulated_entity
- 301 application_submission rows with the same issue
- person_other_names rows with no person_details_id
Worth having Umair/Yves look at these when they can.

Two things I found along the way:
1. On a fresh environment, fact_submissions needs its staging parent (stg_submsn_wrkflw_status), so I used tag:ivv +tag:permitmod. I'd like to make the same change on the dev schedule so it doesn't depend on old tables being there.
2. The runner has a broken Python env in one of its build folders (jobs landing there fail with "No module named dbt"). A retry fixed it; I'm asking Ben to clean that folder.

OK to promote test -> production? That also brings the Oracle client path fix, so prod Oracle loads work again.
