$ErrorActionPreference = 'Continue'
$clientDir = 'C:\Program Files\Oracle\instantclient_23_26'   # change if your client is elsewhere

Write-Host "`n=== 1. Network check to prddb3:1534 ===" -ForegroundColor Cyan
$net = Test-NetConnection prddb3.ad.ttb.gov -Port 1534 -WarningAction SilentlyContinue
Write-Host "TcpTestSucceeded: $($net.TcpTestSucceeded)  (RemoteAddress: $($net.RemoteAddress))"

Write-Host "`n=== 2. Oracle client check ===" -ForegroundColor Cyan
$oci = Join-Path $clientDir 'oci.dll'
Write-Host "oci.dll found at $oci : $(Test-Path $oci)"

Write-Host "`n=== 3. Turn on thick mode for this window ===" -ForegroundColor Cyan
$env:ORACLE_CLIENT_BIN_DIR = $clientDir
Write-Host "ORACLE_CLIENT_BIN_DIR = $env:ORACLE_CLIENT_BIN_DIR"

Write-Host "`n=== 4. Test thick mode loads (no login) ===" -ForegroundColor Cyan
uv run python -c "import os, oracledb; oracledb.init_oracle_client(lib_dir=os.environ['ORACLE_CLIENT_BIN_DIR']); print('Thick mode OK, client version:', oracledb.clientversion())"

Write-Host "`n=== Done. If all good, run your usual extract command in THIS same window. ===" -ForegroundColor Green
