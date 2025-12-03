Каждый алгоритм шифрования - отдельная запись в keytab.  
**RC4-HMAC-NT** - алгоритм по умолчанию для компьютеров.  

ktpass сама регистрирует SPN.  

**Key Version Number (KVNO)** хранится в атрибуте **msDS-KeyVersionNumber** учётной записи в AD.  
Для добавления spn в keytab без поднятия версии vno используются аргументы `-setpass и -pass` с указанием ранее использованного пароля.
Значение vno содержится в TGS клиента. Сервер ищет запись в keytab с идентичным vno и алгоритмом шифрования.  

Просмотр keytab (в windows можно использовать MIT Kerberos for Windows)
```
c:\tools\MITKerberos\klist.exe -e -t -k -t c:\temp\my-server.keytab
```

Пример для Kaspersky Web Traffic Security.  
KWTS, KSMG требует корректного разрешения обратной зоны DNS, так как (проверено wireshark) они используют значение PTR в sname (странно). Если PTR не разрешается, в sname будет IP-адрес, что гарантированно приведет к ошибке PRINCIPAL UNKNOWN. При создании логинов учетных записей пользователей надо учитывать их регистрозависимость. Имя домена в UPN - всегда заглавными.
```
rem LDAP
ktpass.exe -princ kwts@CONTOSO.TEST -mapuser kwts@CONTOSO.TEST -crypto AES256-SHA1 -ptype KRB5_NT_PRINCIPAL -setupn -pass find-the-pass-in-keepass -out c:\temp\kwts\kwts.keytab

rem SSO
ktpass.exe -princ HTTP/skwts.contoso.test@CONTOSO.TEST -mapuser CONTOSO\skwts01$ -setupn -crypto RC4-HMAC-NT -ptype KRB5_NT_PRINCIPAL -pass find-the-pass-in-keepass -out C:\Temp\kwts\adm-skwts.keytab
```