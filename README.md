All 5 use Environment dev, Protect ✔ and Expand variable reference unticked.

1.

SRC_PG_HOST_BUSINESS_LAYER
oa-dev-flexible-server.postgres.database.usgovcloudapi.net

2.

SRC_PG_PORT_BUSINESS_LAYER
5432

3.

SRC_PG_DATABASE_BUSINESS_LAYER
oablmsdb

4.

SRC_PG_USER_BUSINESS_LAYER
dev_dabl_srvc_acct

5. Set this one to Masked.

SRC_PG_PASSWORD_BUSINESS_LAYER

For the value, copy the password straight from Yves’s Teams message, without the quotes.

Rerun variable (on the New pipeline page, not in Settings):

EL_ORACLE_TARGET_ENABLED
true
