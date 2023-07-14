На Windows Server 2016 и новее нет текстового файла журнала обновлений `C:\Windows\WindowsUpdate.log`. Логи ведутся в формате `*.etl`, файлы хранятся в каталоге `C:\Windows\Logs\WindowsUpdate`

Для рендеринга в текстовый файл используется командлет `Get-WindowsUpdateLog`. 
При этом в Windows Server 2019 файлы etl содержат необходимую текстовую информацию для рендеринга

```
For Windows 10 versions prior to 1709 (OS Build 16299), this cmdlet requires access to a Microsoft symbol server, and log decoding must be run from a Windows 10 version earlier than 1709. 
Logs from Windows 10, version 1709 onward do not require a Microsoft symbol server, and need to be decoded from Windows 10, versions 1709 or higher.
```
В Windows Server 2016 нужны файлы символов `*.pdb` компонентов службы обновления. Командлет ищет символы в каталоге текущего пользователя `%temp%\WindowsUpdateLog\SymCache`. Если символы не найдены, делается попытка их скачать. В случаях, когда сервер не имеет доступа в Интернет, файлы не будут скачаны, а журнал будет иметь следующий нечитаемый вид:
```
1601.01.01 03:00:00.0000000 356   2076                  Unknown( 35): GUID=fbf46613-33f0-3872-c248-268156b5ca06 (No Format Information found).
1601.01.01 03:00:00.0000000 356   2076                  Unknown( 10): GUID=fbf46613-33f0-3872-c248-268156b5ca06 (No Format Information found).
1601.01.01 03:00:00.0000000 356   1652                  Unknown( 35): GUID=fbf46613-33f0-3872-c248-268156b5ca06 (No Format Information found).
```

Для того, чтобы скачать символы необходима утилита symchk.exe и библиотека symbolcheck.dll из WDK.

### На исходной системе ###

Создаем файл wu-files.txt со следующим содержимым
```
c:\windows\system32\storewuauth.dll
c:\windows\system32\wuapi.dll
c:\windows\system32\wuauclt.exe
c:\windows\system32\wuaueng.dll
c:\windows\system32\wuautoappupdate.dll
c:\windows\system32\wuuhext.dll
c:\windows\system32\wuuhmobile.dll
```
Запускаем  
`symchk.exe /it wu-files.txt /om wu-manifest.txt`

Полученный файл wu-manifest.txt копируем на машину с доступом в Интернет.
```
storewuauth.pdb,27D5ECAC948342D4AE59FE1C3DB56BE51,1
storewuauth.dll,604069b12f000,1
wuapi.pdb,7AC7EDE586B443DABFD4B501141C86911,1
wuapi.dll,628070c1d7000,1
wuauclt.pdb,B0171E97D2E34B7B994740BB0C6CD3B51,1
wuauclt.exe,613d5e5fb000,1
wuaueng.pdb,7BEF8CEA9BE646159FF74938A638EF1C1,1
wuaueng.dll,613d5cdf241000,1
wuautoappupdate.pdb,D54F7430028245B7A71DC655316A04E21,1
wuautoappupdate.dll,5ff78e70e000,1
wuuhext.pdb,0A42A6B43EE545B7AB42D1B8B569DADB1,1
wuuhext.dll,613d5ce667000,1
```

### На системе с доступом в Интернет ###

В системе должен быть установлен Windows SDK. Файлов `symchk.exe` и `symbolcheck.dll` недостаточно, без полного набора файлов возвращается ошибка:
```
SYMCHK: storewuauth.pdb      ERROR - Unable to download file. Error reported was 2
SYMCHK: storewuauth.dll      ERROR - Unable to download file. Error reported was 2
```
Из каталога `C:\Program Files (x86)\Windows Kits\10\Debuggers\x64` выполняем следующие команды:
```
mkdir C:\symbols\
symchk.exe /im wu-manifest.txt /s srv*C:\symbols\*https://msdl.microsoft.com/download/symbols
```



>If you include the string `srv*localcache*symbolstore` in your symbol path, the debugger uses a symbol server to get symbols from the symbolstore and caches them in the localcache directory. For example, the following command tells the debugger to get symbols from the [Microsoft symbol server](https://msdl.microsoft.com/download/symbols) store and cache the symbols in `c:\MyServerSymbols`.
`.sympath srv*C:\MyServerSymbols*https://msdl.microsoft.com/download/symbols`
https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/symbol-path

Файлы символов будут скачаны в каталог `c:\symbols\`  
Скачанные директории с  файлами копируем в каталог `%temp%\WindowsUpdateLog\SymCache (C:\Users\gotch\AppData\Local\Temp\WindowsUpdateLog\SymCache)` на исходной машине.  
Запускаем `Get-WindowsUpdateLog` и убеждаемся, что теперь файл рендерится корректно.
```
2023.06.29 21:13:54.0199385 984   4288  Agent           WU client version 10.0.14393.4651
2023.06.29 21:13:54.0200794 984   4288  Agent           SleepStudyTracker: Machine is non-AOAC. Sleep study tracker disabled.
2023.06.29 21:13:54.0201808 984   4288  Agent           Base directory: C:\Windows\SoftwareDistribution
2023.06.29 21:13:54.0205459 984   4288  Agent           Datastore directory: C:\Windows\SoftwareDistribution\DataStore\DataStore.edb
```
[Offline Symbols for Windows Update](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/symbols-windows-update)  
[Using a Manifest File with SymChk](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/using-a-manifest-file-with-symchk)

For Windows 10 versions prior to 1709 (OS Build 16299), this cmdlet requires access to a Microsoft symbol server, and log decoding must be run from a Windows 10 version earlier than 1709. Logs from Windows 10, version 1709 onward do not require a Microsoft symbol server, and need to be decoded from Windows 10, versions 1709 or higher.