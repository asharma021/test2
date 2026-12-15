Get-ChildItem -Path "$env:USERPROFILE","C:\","D:\" -Directory -Filter "oa-business-layer*" -Recurse -Depth 4 -ErrorAction SilentlyContinue | Select-Object FullName
