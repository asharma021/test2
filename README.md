cd C:\path\to\oa-business-layer     # your repo folder
uv run python -c "import os, oracledb; oracledb.init_oracle_client(lib_dir=os.environ['ORACLE_CLIENT_BIN_DIR']); print('Thick mode OK, client version:', oracledb.clientversion())"
