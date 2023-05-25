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