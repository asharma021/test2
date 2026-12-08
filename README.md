Promote development to test: prod_mirror duplicate fix, re-enable VW_FACT_SOT_FST_RETURNS


## What & why

Promotes the latest development changes to test:
- Duplicate-target fix in postgres tables.yml (MR !52): prod_mirror stops when two entries write
  the same target table. This unblocks the weekly test mirror (#73220 failed after 40s).
  Approved by Josh and Yves.
- Re-enables VW_FACT_SOT_FST_RETURNS in the Oracle E&L (DI-4653), now that the view's
  ORA-01841 issue is fixed. Oracle E&L runs only in prod, so no effect in test.
- Other development changes since the last promotion, including the dbt package-lock pin
  to the internal mirrors.

## Type of change

- [x] dbt models / macros / tests / seeds
- [x] Extract/load (`src/extract_load/`, `tables.yml`)
- [ ] CI/CD, tooling, or developer setup
- [ ] Reference Data Update
- [ ] Documentation only

## Data impact

- Models / sources affected: postgres tables.yml (duplicate entries commented out; prod load
  unchanged), oracle tables.yml (VW_FACT_SOT_FST_RETURNS loads again in prod).
- Needs a full refresh after merge (`dbt_load_mode=full`)? no for dbt; a one-time full-refresh
  prod_mirror will be run on test.
- Grain, key, or column renames that affect downstream consumers? no
- Validation: on test, run prod_mirror (full refresh), then the dbt build with refresh_ref_data=true.
  Same steps passed on dev (pipeline #73126).

## Checklist

- [ ] `uv run pre-commit run` passes: covered by development pipelines
- [ ] `uv run pyright` passes: N/A for our changes
- [ ] `uv run bl evaluate` reviewed: N/A for our changes
