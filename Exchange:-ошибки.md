### The seeding operation failed. Error: An error occurred while performing the seed operation. Error: Failed to notify source server ‘’ about the local truncation point. Hresult: **0xc8000713**. Error: Unable to find the file. 

При добавлении копии

* Размонтировать базу
* Убедиться, что она в Clean Shutdown (eseutil /mh D:\db01\db01.edb)
* Убрать логи
* Смонтировать
* Повторить создание копии


### Message : Error: Mailbox changes failed to replicate. Database e725c402-150d-40aa-819f-3637184e7890 doesn't satisfy the constraint SecondCopy because the commit time 9/13/2021 9:59:38 AM isn't guaranteed by replication time 12/31/9999 11:59:59 PM.

При добавлении копии

`Set-MailboxDatabase -identity <target database> -DataMoveReplicationConstraint None`

### MSExchange Configuration Core Event ID1 he type initializer for 'Microsoft.Exchange.Configuration.TenantMonitoring.TenantMonitor' threw an exception

```
Log Name:      Application
Source:        MSExchange Configuration Core
Event ID:      1
Level:         Error
Description:
The description for Event ID 1 from source MSExchange Configuration Core cannot be found. 
The following information was included with the event: 
13688
w3wp.exe
Exception from  CmdletHealthCountersModule.Task_IterateCompleted: System.TypeInitializationException: The type initializer for 'Microsoft.Exchange.Configuration.TenantMonitoring.TenantMonitor' threw an exception. ---> System.InvalidOperationException: Cannot load Counter Name data because an invalid index '' was read from the registry.
```

Помогло:  
```
lodctr /r
cd C:\windows\SysWOW64
lodctr /r
```

>Есть предположение, что надо просто загрузить два раза (lodctr /r [Error 2...] lodctr /r [OK])

Не помогло:  
https://learn.microsoft.com/en-US/exchange/troubleshoot/setup/event-106-msexchange-common
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Perflib\009\

`New-perfcounters –definitionfilename “C:\Program Files\Microsoft\Exchange Server\V15\Setup\Perf\MSExchangeTenantMonitoringPerformanceCounters.xml"`


### The Cluster Service service depends on the Csv File System Driver service which failed to start because of the following error: 
The system cannot find the file specified.

> The Cluster Virtual Miniport Driver service failed to start due to the following error: 
> The service cannot be started, either because it is disabled or because it has no enabled devices associated with it.

**Причина**

Отсутствует Microsoft Failover Cluster Virtual Adapter

**Решение**

Установить карту вручную через Add Legacy Hardware