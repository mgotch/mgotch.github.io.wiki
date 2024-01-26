### Работа с датой ###
``` powershell
(Get-Date).toString("yyyy/MM/dd HH:mm:ss")
get-date -f yyyyMMdd_hhmmss

if (($ADuser.accountExpires -eq "9223372036854775807") -or ($ADuser.accountExpires -eq "0")){$expires = "Never"} else {$expires = ([datetime]::fromfiletime($ADuser.accountExpires)).ToString("yyyy.MM.dd")}

Select *, @{Name="Fired";Expression = {[Datetime]::ParseExact($_.Датаувольнения, 'dd.MM.yyyy', $null)}}

```

```
$date = "03.12.2023"

$culture = Get-Culture
$culture = [System.Globalization.CultureInfo]::CreateSpecificCulture("ru-ru")

$date.ToDateTime($culture)
$date.ToDateTime($null)
```
### Проверка и создание каталога ###
```powershell
if (!(test-path $reportFolder)){New-Item -Path $reportFolder -ItemType directory}
```

