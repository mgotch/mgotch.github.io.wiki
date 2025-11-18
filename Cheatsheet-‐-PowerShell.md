### Быстро и медленно
#### Чтение файла
Медленно:
`Get-Content `  
Быстро:
` [System.IO.File]::ReadAllLines($_.FullName) `

#### Создание массива
Медленно:
```
# на каждой операции += создается новый массив на один элемент больше, и в него копируется старый массив
$reportline = [PSCustomObject]@{}
$report = @()
$report += $reportline
```
Быстро:
```
$report = New-Object System.Collections.Generic.List[PSCustomObject]
[void]$report.Add($reportline)
```
#### Выбор уникальных значений
Медленно:
`$report| select -Unique Voucher, vouchernum|measure `  
Быстро:
` $report| sort -Unique Voucher, vouchernum|measure `

### Работа с датой
``` powershell
(Get-Date).toString("yyyy/MM/dd HH:mm:ss")
get-date -f yyyyMMdd_hhmmss

# истечение срока действия учетной записи
if (($ADuser.accountExpires -eq "9223372036854775807") -or ($ADuser.accountExpires -eq "0")){
    $expires = "Never"
}
# истечение пароля
[datetime]::FromFileTime($ADuser."msDS-UserPasswordExpiryTimeComputed")

([datetime]::FromFileTime($ADuser.accountExpires)).ToString("yyyy.MM.dd")}

# LastLogonTimestamp - реплицируемый вариант LastLogon
[datetime]::FromFileTime(LastLogonTimestamp)

$timestamp = $([DateTime]::now.Tostring("yyyyMMdd_HHmmss"))

#Unix Timestamp
$date = (Get-Date 01.01.1970) + ([System.TimeSpan]::fromseconds($hist.clock))
```
Конверсия строки в дату
``` powershell
$date = "03.12.2023"
[Datetime]::ParseExact($date, 'dd.MM.yyyy', $null)

$culture = Get-Culture
$culture = [System.Globalization.CultureInfo]::CreateSpecificCulture("ru-ru")

$date.ToDateTime($culture)
$date.ToDateTime($null)
```

### Проверка и создание каталога
```powershell
if (!(test-path $reportFolder)){New-Item -Path $reportFolder -ItemType directory}
```

### Группы AD ###
``` powershell
$ps = Get-ADComputer "computer" –Properties MemberOf 
$groups = $pc.MemberOf|?{$_ -like '*computers_*'}
#OR#
$groups = Get-ADPrincipalGroupMembership $pc.SamAccountName|?{$_.name -like '*computers_*'}
```
Рекурсивно: https://www.sysadmins.lv/blog-en/efficient-way-to-get-ad-user-membership-recursively-with-powershell.aspx
```powershell
$username = 'mgoch'
$dn = (Get-ADUser $username).DistinguishedName
#Get-ADGroup -LDAPFilter ("(member:1.2.840.113556.1.4.1941:={0})" -f $dn) | select -expand Name | sort Name  
Get-ADGroup -LDAPFilter ("(member:1.2.840.113556.1.4.1941:=$dn)") | select -expand Name | sort Name  

# https://learn.microsoft.com/en-us/windows/win32/adsi/search-filter-syntax
#<attribute name>:<matching rule OID>:=<value>
#1.2.840.113556.1.4.1941 | LDAP_MATCHING_RULE_IN_CHAIN | This rule is limited to filters that apply to the DN. This is a special "extended" match #operator that walks the chain of ancestry in objects all the way to the root until it finds a match.
# То есть, если у группы в свойстве member нет этого dn, но есть другие dn, то ищем в других dn по дереву. Нашли в потомках, значит возвращаем оригинальную группу
```

### Работа с реестром
```powershell
# .NET
# RegistryHive https://learn.microsoft.com/ru-ru/dotnet/api/microsoft.win32.registryhive?view=net-8.0
# SetValue https://learn.microsoft.com/ru-ru/dotnet/api/microsoft.win32.registrykey.setvalue?view=net-8.0
$reg = [Microsoft.Win32.RegistryKey]::OpenRemoteBaseKey('LocalMachine', $computer)
$regkey = $reg.OpenSubkey("SYSTEM\CurrentControlSet\Control\Session Manager\CProIntegrity",$true)
$regkey.SetValue("CheckMode",0)
$regkey.SetValue("FileCheckCycle",0)
# PoSH
$hklm = "HKLM:\SYSTEM\CurrentControlSet\Control\Session Manager\CProIntegrity" 
Invoke-Command -ComputerName $computer -ScriptBlock {set-ItemProperty -Path $using:hklm -Name CheckMode -Value 0 -Verbose} -Verbose
Invoke-Command -ComputerName $computer -ScriptBlock {set-ItemProperty -Path $using:hklm -Name FileCheckCycle -Value 0 -Verbose} -Verbose
```
### Массивы байтов
https://renenyffenegger.ch/notes/Windows/PowerShell/language/type/array/byte/index
``` powershell
# эти массивы идентичны
[byte[]] $byte_array = 65,66,67,90
[byte[]] $another_array = 0x41, 0x42, 0x43, 0x5A

# Если в оригинале с разделителем-пробелом (как в реестре)
$string = "41 42 43 5A"
[byte[]]$ByteArray = $string -split ' ' -replace '..', '0x$&'

# Если в оригинале потоком (как в групповой политике)
$string = "4142435A"
[byte[]]$ByteArray =  $string -split '(..)' -ne '' -replace '..', '0x$&'

# File content as byte array
# A file can be read into a byte array with the method [System.IO.File]::ReadAllBytes and written with [System.IO.File]::WriteAllBytes.
# Alternatively, the get-content cmdLet can be used with -encoding byte -raw or -asByteStream to get a file's content as byte array.

Set-Content "c:\temp\file.bin" -Value $byteArray -Encoding byte
```

### Запуск внешних команд
```
& команда "строковый массив аргументов"
& git "commit", "-m", ""initial""
$log = & git "commit", "-m", ""initial""
```
### Типы в сборке
```
[System.Reflection.Assembly]::LoadFrom(" E:\Temp\SMBServer\net20\SMBLibrary.dll").GetTypes()| %{$_.FullName}
```