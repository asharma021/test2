Hi Ben - a couple of things when you get a chance:

1. Prod run didn't start: the 12/15 4 AM prod E/L pipeline (#74182) never ran. Every job sat "pending, no matching runners" for about 2 hours, so it looks like the python-app05 runner was offline around 4-6 AM. Was there a reboot or patching on that server overnight? If there's a regular maintenance window, we may want to move the prod schedule. I'll check this morning's run.

2. Informix: the ODBC driver on python-app05 is working now (it reaches thqpipcc:1504), but all 23 tables fail at login with error -951: "Incorrect password or user uccxhruser@HWPOAAPP05 is not known on the database server". Can you check the uccxhruser password in the shared env file, and check with the UCCX DBA that this user is allowed to connect from HWPOAAPP05?

Thanks!
