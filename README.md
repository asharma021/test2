cd <your oa-business-layer repo folder>
$env:EL_ENV_FILE = '\\thqpcelerra01\ttb_common\_OA_Data_Sharing\OA\dbt_dev_env\extract_load.env'
$env:ORACLE_CLIENT_BIN_DIR = 'C:\Program Files\Oracle\instantclient_23_26'
uv run extract-load-oracle --select dabl_dim_us_states --verify-only
