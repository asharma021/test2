Hi Ben (cc Josh, Yves),

Thanks for flagging this. Here's what's happening and the fix:

Cause: The shared env file has the AVD Oracle client path (C:\Program Files\Oracle\instantclient_23_26). Per Yves, that stays as-is so developers can run on their AVDs. But the prod Oracle job was also reading that path, and it doesn't exist on the Python server, so all 163 tables failed.

Fix (two settings, as you suggested):
- Shared env file: keeps the AVD path for developers.
- Prod pipeline job: now sets its own server path (D:\Oracle\product\21.0.0\client_1\bin) as a CI variable. A CI variable always wins over the env file, so prod always uses the server path.

Status: The fix is tested and on the test branch. Test is fully validated (mirror 277 tables with 0 errors, dbt run/test green). Josh, once you approve test -> production, the next 4 AM run should load all 163 Oracle tables.

Ben: no need to change anything on the server's C: drive; the fix is in the pipeline. Could you send me the job number or error from the run after your C: drive change (53 tables loaded, then a new error)? I want to make sure that's not a separate issue.

Thanks,
Aashish
