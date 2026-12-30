DI-4667 (close as Done)
Promotion guide merged to development (MR !188) as docs/PROMOTION_GUIDE.md: dev → test → prod MR flow, approval rules per target branch, protected branch settings, pre-prod checklist and steps if a prod run fails. Approved by Yves. Closing.

DI-4668 (close as Done)
E/L runbook merged to development (MR !188) as docs/EL_RUNBOOK.md: pipeline overview and schedules, promotion flow and approvals, pipeline inputs and common recipes, troubleshooting, open items and contacts. Approved by Yves. Closing.

DI-4655
Troubleshooting with Ben (12/29):
- Network confirmed good: Test-NetConnection thqpipcc.ad.ttb.gov port 1504 → TcpTestSucceeded True.
- Pipeline reaches the Informix server (host/port/server from the EL env file are correct).
- Login still fails for all tables: -951 "Incorrect password or user uccxhruser@HWPOAAPP05.ad.ttb.gov is not known on the database server". The "@HWPOAAPP05" part is the client host name; the user being sent is uccxhruser.
- Ben is sending the error to the UCCX/Informix admin to confirm the uccxhruser password and that it can connect from HWPOAAPP05, and to reset the password. Once the env file is updated, I'll rerun to confirm.
