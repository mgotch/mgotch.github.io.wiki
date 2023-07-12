На Windows Server 2016 и новее нет текстового файла журнала обновлений. Логи ведутся в формате *.etl, файлы хранятся в каталоге `C:\Windows\Logs\WindowsUpdate`

Для рендеринга в текстовый файл используется командлет `Get-WindowsUpdateLog`. Для его работы нужны файлы символов `*.pdb` компонентов службы обновления. Командлет ищет символы в каталоге текущего пользователя `%temp%\WindowsUpdateLog\SymCache`. Если символы не найдены, делается попытка их скачать. С случаях, когда сервер не имеет доступа в Интернет, файлы не будут скачаны, а журнал будет иметь следующий нечитаемый вид:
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

Полученный файл wu-manifest.txt копируем на машину с доступом в интернет.

### На системе с доступом в Интернет ###

В системе должен быть установлен WDK.

Выполняем следующие команды
```
mkdir C:\symbols\
symchk.exe /im wu-manifest.txt /s srv*C:\symbols\*https://msdl.microsoft.com/download/symbols
```

Файлы символов будут скачаны в каталог `c:\symbols\`  
Скачанные директории с  файлами копируем в каталог `%temp%\WindowsUpdateLog\SymCache (C:\Users\gotch\AppData\Local\Temp\WindowsUpdateLog\SymCache)` на исходной машине.  
Запускаем `Get-WindowsUpdateLog` и убеждаемся, что теперь файл рендерится корректно.

[Offline Symbols for Windows Update](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/symbols-windows-update)  
[Using a Manifest File with SymChk](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/using-a-manifest-file-with-symchk)