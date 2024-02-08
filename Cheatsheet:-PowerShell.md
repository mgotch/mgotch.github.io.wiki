### Работа с датой ###
``` powershell
(Get-Date).toString("yyyy/MM/dd HH:mm:ss")
get-date -f yyyyMMdd_hhmmss

if (($ADuser.accountExpires -eq "9223372036854775807") -or ($ADuser.accountExpires -eq "0")){$expires = "Never"} else {$expires = ([datetime]::fromfiletime($ADuser.accountExpires)).ToString("yyyy.MM.dd")}

$timestamp = $([DateTime]::now.Tostring("yyyyMMdd_HHmmss"))
```

Конверсия строки в дату
```
$date = "03.12.2023"
[Datetime]::ParseExact($date, 'dd.MM.yyyy', $null)

$culture = Get-Culture
$culture = [System.Globalization.CultureInfo]::CreateSpecificCulture("ru-ru")

$date.ToDateTime($culture)
$date.ToDateTime($null)
```
### Проверка и создание каталога ###
```powershell
if (!(test-path $reportFolder)){New-Item -Path $reportFolder -ItemType directory}
```

