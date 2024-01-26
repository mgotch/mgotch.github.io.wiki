### Работа с датой ###
``` powershell
(Get-Date).toString("yyyy/MM/dd HH:mm:ss")
get-date -f yyyyMMdd_hhmmss
```

### Проверка и создание каталога ###
```powershell
if (!(test-path $reportFolder)){New-Item -Path $reportFolder -ItemType directory}
```