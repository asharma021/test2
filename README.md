Hi Josh, good progress on the mirror:

The duplicate-table fix (MR !52) unblocked prod_mirror on dev. The first run copied 179 tables (121M rows) including raw_quest.
With that, the full dbt build passed on dev without allow-failure (pipeline #73126): ref data, dbt_run, dbt_test and Pages all green.
Most of the remaining mirror failures were one safety check: dev had been loaded directly from sources during earlier testing, so the stored watermarks didn’t match the mirror. A one-time full-refresh mirror on dev is running now (started ~10:40, about 4–5 hrs).

After it finishes: the same on test, then set the weekly schedule inputs (prod_mirror=true, extract_load_only=true) so it runs on its own. OK to update the schedules?

If it has finished: replace the last bullet with:

The one-time full-refresh mirror on dev finished (pipeline #____): __ tables loaded; the remaining failures are only tables that don’t exist in prod yet (Informix/UCCX, workflows792026, new IVV tables).
