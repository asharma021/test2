Thanks Ben, that explains the 12/15 run. Today's 4 AM run did start, and SQL Server loaded fine.

One new issue from today's run (#74295): the Oracle load failed on all 163 tables. ORACLE_CLIENT_BIN_DIR in the shared prod env file is set to the laptop path again (C:\Program Files\Oracle\instantclient_23_26). On python-app05 it needs to be D:\Oracle\product\21.0.0\client_1\bin. Can you change it back? Then I'll retry the Oracle job.

I'm also adding the server path straight into the CI job, so this can't break prod again. For laptop testing, that setting should go in a personal env file, not the shared one.

Thanks for checking the Informix password too!
