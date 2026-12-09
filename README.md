
Dev: working. The weekly schedule now runs prod_mirror on its own, and the full dbt build passes on dev after the mirror.
Test: the dev → test MR (!__) is waiting for your approval. It has the duplicate-table fix the test mirror needs. Once it's merged, I'll run a one-time full-refresh mirror on test, then the dbt build there.
Open item: the weekly dev mirror hit the 6-hour limit. A few small iris_xref tables take ~6 minutes each in the step that replaces old rows with the new ones by key; copying the data itself takes under a second. For now we could raise the timeout on prod_mirror or skip those tables. Happy to show you the log if that's easier.
