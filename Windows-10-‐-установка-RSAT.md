Потребуется диск "Windows Features on Demand 2004" **en_windows_10_features_on_demand_part_1_version_2004_x64_dvd_7669fc91.iso** (совместим с более новыми версиями, проверено на финальной 22H2)

```
DISM /online /add-capability /CapabilityName:Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0 /source:"c:\Temp\en_windows_10_features_on_demand_part_1_version_2004_x64_dvd_7669fc91" /LimitAccess

Get-WindowsCapability -Online|?{$_.name -like '*rsat*'}|Add-WindowsCapability -Online -LimitAccess -Source "c:\Temp\en_windows_10_features_on_demand_part_1_version_2004_x64_dvd_7669fc91"
```