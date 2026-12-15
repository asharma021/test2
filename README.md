$ErrorActionPreference = 'Continue'
cd "C:\Users\SharmaAashishR\oa-business-layer"

# 1. Thick mode + clear the shared-file setting
$env:ORACLE_CLIENT_BIN_DIR = 'C:\Program Files\Oracle\instantclient_23_26'
Remove-Item Env:EL_ENV_FILE -ErrorAction SilentlyContinue

# 2. Create personal env file from the example (only if it doesn't exist yet)
$example = Get-ChildItem -Recurse -Filter 'extract_load.env.example' -ErrorAction SilentlyContinue | Select-Object -First 1
if (-not (Test-Path .\extract_load.env)) { Copy-Item $example.FullName .\extract_load.env; Write-Host "Created extract_load.env from $($example.FullName)" }
else { Write-Host "extract_load.env already exists, using it" }

# 3. Make sure git ignores it (should print the file name)
Write-Host "Git ignored: $(git check-ignore extract_load.env)"

# 4. Fill in ORACLE_USER / ORACLE_PASSWORD + Postgres target values, SAVE, then CLOSE Notepad
Start-Process notepad .\extract_load.env -Wait

# 5. Verify-only test on one table (connects and counts, loads nothing)
uv run python -m extract_load.oracle --verify-only --select dim_compliances --log-file logs\oracle_verify_test.log
