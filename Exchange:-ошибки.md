### The seeding operation failed. Error: An error occurred while performing the seed operation. Error: Failed to notify source server ‘’ about the local truncation point. Hresult: **0xc8000713**. Error: Unable to find the file. 

* Размонтировать базу
* Убедиться, что она в Clean Shutdown (eseutil /mh D:\db01\db01.edb)
* Убрать логи
* Смонтировать
* Повторить создание копии