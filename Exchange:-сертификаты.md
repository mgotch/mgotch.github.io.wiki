#### Пример шаблона
[Шаблон](https://github.com/mgotch/mgotch.github.io/blob/main/files/Exchange/owa.inf)
```
[Version] 
Signature="$Windows NT$"

[NewRequest]
Subject = "CN=owa.mgotch.github.io;O = Github;L = Saratov;C = RU"
Exportable = TRUE   ; TRUE = Private key is exportable
KeyLength = 2048     ; Valid key sizes: 1024, 2048, 4096, 8192, 16384
KeySpec = 1          ; Key Exchange – Required for encryption
KeyUsage = 0xA0      ; Digital Signature, Key Encipherment
MachineKeySet = True
ProviderName = "Microsoft RSA SChannel Cryptographic Provider"
RequestType = PKCS10 ; or CMC.

[EnhancedKeyUsageExtension]
OID=1.3.6.1.5.5.7.3.1 ; Server Authentication
OID=1.3.6.1.5.5.7.3.2 ; Client Authentication

[Extensions]
2.5.29.17 = "{text}"
_continue_ = "DNS=smail01.mgotch.github.io&"
_continue_ = "DNS=smail02.mgotch.github.io&"
_continue_ = "DNS=smail01&"
_continue_ = "DNS=smail02&"
_continue_ = "DNS=autodiscover.mgotch.github.io&"
_continue_ = "IPADDRESS=192.168.6.102&"
_continue_ = "IPADDRESS=192.168.6.103&"

[RequestAttributes]
CertificateTemplate = WebServer  ; Modify for your environment by using the LDAP common name of the template.
```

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