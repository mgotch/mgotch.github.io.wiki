# Как устанавливать кумулятивные обновления

### На DC 
```
setup.exe /PrepareAD /IAcceptExchangeServerLicenseTerms
setup.exe /PrepareAllDomains /IAcceptExchangeServerLicenseTerms
```
### На обновляемом сервере

Перевести в режим обслуживания

```
$MyServer = $env:COMPUTERNAME  
$MyServer Set-ServerComponentState  
$MyServer -Component HubTransport -State Draining -Requester Maintenance  
Restart-Service MSExchangeTransport  
Restart-Service MSExchangeFrontEndTransport  
Redirect-Message -Server $MyServer -Target <targetserver>  
Suspend-ClusterNode $MyServer  
Set-MailboxServer $MyServer -DatabaseCopyActivationDisabledAndMoveNow $True   
Set-MailboxServer $MyServer -DatabaseCopyAutoActivationPolicy Blocked  
Set-ServerComponentState $MyServer -Component ServerWideOffline -State Inactive -Requester Maintenance`
```

Установить пакет обновления

`Setup.exe /Mode:Upgrade /IAcceptExchangeServerLicenseTerms`

Вывести сервер из режима обслуживания
```
$MyServer = $env:COMPUTERNAME  
$MyServer  
Set-ServerComponentState $MyServer -Component ServerWideOffline -State Active -Requester Maintenance  
Resume-ClusterNode $MyServer  
Set-MailboxServer $MyServer -DatabaseCopyActivationDisabledAndMoveNow $False  
Set-MailboxServer $MyServer -DatabaseCopyAutoActivationPolicy Unrestricted  
Set-ServerComponentState $MyServer -Component HubTransport -State Active -Requester Maintenance Restart-Service MSExchangeTransport  
Restart-Service MSExchangeFrontEndTransport  
Get-ServerComponentState $Myserver`
```
