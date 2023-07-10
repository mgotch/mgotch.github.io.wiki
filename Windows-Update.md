### Offline Symbols for Windows Update
[https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/symbols-windows-update](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/symbols-windows-update)

Var 1  
Copy all the files in **%temp%\WindowsUpdateLog\SymCache** from the online machine to **%temp%\WindowsUpdateLog\SymCache** on the offline machine. 

Var 2

```
files.txt  
c:\windows\system32\storewuauth.dll
c:\windows\system32\wuapi.dll
c:\windows\system32\wuauclt.exe
c:\windows\system32\wuaueng.dll
c:\windows\system32\wuautoappupdate.dll
c:\windows\system32\wuuhext.dll
c:\windows\system32\wuuhmobile.dll
```

На исходной машине  
`symchk.exe /it files.txt /om wu.txt`

На машине с Интернет
```
mkdir C:\symbols\
symchk.exe /im wu.txt /s srv*C:\symbols\*https://msdl.microsoft.com/download/symbols
```


### Using a Manifest File with SymChk
[https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/using-a-manifest-file-with-symchk](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/using-a-manifest-file-with-symchk)