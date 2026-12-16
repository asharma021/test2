Hi Umair - Ben asked me to help get your Oracle connection working. A few things:

1. Did the shared prod env file get changed for laptop testing? This morning's prod Oracle load failed on all 163 tables because ORACLE_CLIENT_BIN_DIR there is now C:\Program Files\Oracle\instantclient_23_26 (laptop path). The server needs D:\Oracle\product\21.0.0\client_1\bin. Not blaming anyone, just want to make sure we put it back and keep laptop settings out of the shared file.

2. For your laptop/AVD: put ORACLE_CLIENT_BIN_DIR in your own environment or a personal extract_load.env, not the shared file or the repo .env (the code ignores the repo .env for this).

3. On my AVD, the network to prddb3:1534 is open and thick mode loads fine. If yours still drops with DPY-4011 / ORA-12537 in thick mode, it's most likely the DB listener not allowing your machine, which is a DBA ask.

Do you have 15 min today? We can run the test together on your machine. I need to give Josh an update this afternoon.
