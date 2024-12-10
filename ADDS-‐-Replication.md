https://github.com/ryanries/ADReplStatus
``` PowerShell
$repadmin = ConvertFrom-Csv $(repadmin /showrepl * /csv)
$repadmin|Out-GridView
```