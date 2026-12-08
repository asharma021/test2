$f = '\\thqpcelerra01\ttb_common\_OA_Data_Sharing\OA\dbt_dev_env\extract_load.env'
Copy-Item $f "$f.bak-$(Get-Date -f yyyyMMdd-HHmm)"
$t = [IO.File]::ReadAllText($f)
$t = $t -replace '(?m)^(\s*INFORMIX_HOST\s*=)[^\r\n]*',   '${1}thqpipcc.ad.ttb.gov'
$t = $t -replace '(?m)^(\s*INFORMIX_SERVER\s*=)[^\r\n]*', '${1}thqpipcc_uccx'
[IO.File]::WriteAllText($f, $t, (New-Object Text.UTF8Encoding $false))
Select-String -Path $f -Pattern '^\s*INFORMIX_\w*\s*=' | ForEach-Object {
  $k, $v = ($_.Line -split '=', 2); $k = $k.Trim()
  if ($k -match 'PASSWORD') { "$k = (set)" } else { "$k = $($v.Trim())" }
}
