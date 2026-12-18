
Sounds good. The prod schedule is extract_load_only, so the dbt work won't run there. I'll merge !72 when no prod pipeline is running, then rerun Oracle on prod to confirm the fix.

For test: I'll add a temporary permitmod mirror schedule like dev's (mirror -> dbt tag:ivv +tag:permitmod, no Oracle push). Nightly OK, or weekly?
