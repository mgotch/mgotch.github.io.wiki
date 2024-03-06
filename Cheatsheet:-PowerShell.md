<!-- TOC start (generated with https://github.com/derlin/bitdowntoc) -->

- [Работа с датой](#-)
- [Проверка и создание каталога](#--1)
- [Группы AD](#-ad-)

<!-- TOC end -->



<!-- TOC --><a name="-"></a>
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
<!-- TOC --><a name="--1"></a>
### Проверка и создание каталога ###
```powershell
if (!(test-path $reportFolder)){New-Item -Path $reportFolder -ItemType directory}
```

<!-- TOC --><a name="-ad-"></a>
### Группы AD ###
```
$ps = Get-ADComputer "computer" –Properties MemberOf 
$groups = $pc.MemberOf|?{$_ -like '*computers_*'}
#OR#
$groups = Get-ADPrincipalGroupMembership $pc.SamAccountName|?{$_.name -like '*computers_*'}
```
Рекурсивно: https://www.sysadmins.lv/blog-en/efficient-way-to-get-ad-user-membership-recursively-with-powershell.aspx
```
$username = 'mgoch'
$dn = (Get-ADUser $username).DistinguishedName
Get-ADGroup -LDAPFilter ("(member:1.2.840.113556.1.4.1941:={0})" -f $dn) | select -expand Name | sort Name  
```
