$f = '\\thqpcelerra01\ttb_common\_OA_Data_Sharing\OA\dbt_dev_env\extract_load.env'
Select-String -Path $f -Pattern '^\s*INFORMIX_\w*\s*=' | ForEach-Object {
  $k, $v = ($_.Line -split '=', 2); $k = $k.Trim()
  if ($k -match 'PASSWORD') { "$k = (set)" } else { "$k = $($v.Trim())" }
}
