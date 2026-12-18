Hi Josh - MR !72 (test -> production) is up for your review. Heads up: it's 94 files / 86 commits, since it includes everything merged to dev since the last promotion:
- Our E/L changes: Oracle client path fix, retry/reconnect (DI-4660), faster merge, mirror fixes
- Permit Mod dbt models + new macros (negative_id_key_map, flatten_json_paths)
- tables.yml updates for postgres (+753), sqlserver and oracle
- uv.lock / pre-commit / tooling updates

Test is validated (mirror 277 tables/0 errors, dbt_test 203 pass/0 errors).

Since prod Oracle has failed daily since 12/16, I can also open a separate 1-line MR with just the Oracle client path fix so prod is fixed today while you review the full promotion. Want me to do that?
