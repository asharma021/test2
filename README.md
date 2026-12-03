## What & why

prod_mirror fails before copying anything because 9 target tables are defined twice in
postgres tables.yml (job #210436: "raw_myttb_ivv.myttb_address_details is produced by both
the postgres and postgres registries"). The mirror rejects any duplicate target, so test and
dev get no raw data, and the dbt ref-data refresh fails as a result.

Approved by Josh while Umair is out; Umair to do the proper cleanup and renaming. Only
comments out entries; nothing is deleted:
- permit_application `address_details`: same target as the imdata entry, which is kept.
- 8 entries in the `source: DEV` foreignproducer group that write the same tables as the
  prod foreignproducer group (the prod group keeps loading them).

Result: 0 duplicate targets across all registries.

## Type of change

- [ ] dbt models / macros / tests / seeds
- [x] Extract/load (`src/extract_load/`, `tables.yml`)
- [ ] CI/CD, tooling, or developer setup
- [ ] Reference Data Update
- [ ] Documentation only

## Data impact

- Models / sources affected: no change to what prod loads today (the DEV foreignproducer
  group is already excluded in prod). permit_application.address_details stops loading
  until it's renamed per review.
- Needs a full refresh after merge (`dbt_load_mode=full`)? no
- Grain, key, or column renames that affect downstream consumers? no
- Validation plan: on development, run prod_mirror (prod_mirror=true, extract_load_only=true),
  then the dbt build with refresh_ref_data=true. Then the same on test. Not for prod yet.

## Checklist

- [ ] `uv run pre-commit run` passes: not run (YAML only; YAML validated, 0 duplicate targets)
- [ ] `uv run pyright` passes: N/A, no Python changes
- [ ] `uv run bl evaluate` reviewed: N/A, no dbt model changes
