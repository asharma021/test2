$ErrorActionPreference = 'Continue'
cd "C:\Users\SharmaAashishR\oa-business-layer"

# 1. Thick mode for this window
$env:ORACLE_CLIENT_BIN_DIR = 'C:\Program Files\Oracle\instantclient_23_26'

# 2. Get the shared env file path from .gitlab-ci.yml (same one CI uses)
$line = Select-String -Path .gitlab-ci.yml -Pattern 'EL_ENV_FILE\s*:' | Select-Object -First 1
$envFile = (($line.Line -split ':', 2)[1]).Trim().Trim('"', "'")
Write-Host "EL_ENV_FILE from CI: $envFile"
Write-Host "Can I read it: $(Test-Path $envFile)"
$env:EL_ENV_FILE = $envFile

# 3. Pick the first Oracle table for a small test
$tbl = (Select-String -Path src\extract_load\oracle\tables.yml -Pattern 'target_table:\s*(\S+)' | Select-Object -First 1).Matches[0].Groups[1].Value
Write-Host "Test table: $tbl"

# 4. Verify-only (connects and counts, loads nothing)
uv run python -m extract_load.oracle --verify-only --select $tbl --log-file logs\oracle_verify_test.log
