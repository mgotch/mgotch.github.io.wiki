#### Пример шаблона
[Шаблон](https://github.com/mgotch/mgotch.github.io/blob/main/files/Exchange/owa.inf)

#### Запрос сертификата
```
certreq.exe -new owa.inf
certreq -submit -attrib "CertificateTemplate:WebServer"
```
#### Импорт сертификата
```
Set-Location -Path Cert:\LocalMachine\My
Import-PfxCertificate -FilePath "C:\Script\request-certificate\owa\owa.pfx"
```
#### Назначение сертификата
`Enable-ExchangeCertificate -Thumbprint 05D5EF4600756686983D2C23829BBE9EAEEE4A16 -Services IIS`