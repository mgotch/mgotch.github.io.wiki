У нас есть VHD с установленной Windows 7,  мы хотим запустить ОС на компьютере, на котором нет установленной операционной системы.

Проблема  -  отсутствует загрузчик и соответствующие записи в хранилище BCD. 

Решение
1. Загружаемся с установочного диска Windows 7.

Необходимо создать на новом HDD раздел, и скопировать на него **готовый VHD** с Windows 7.

Запускаем cmd.exe (SHIFT+F10) и делаем раздел активным

![image](https://user-images.githubusercontent.com/38715692/229349763-3d45b9c0-d884-4ae6-898a-e234d4102861.png)

2.  Монтируем VHD. Это необходимо, чтобы в дальнейшем утилита bootrec увидела установленную ОС.

![image](https://user-images.githubusercontent.com/38715692/229349769-40acf74f-e6ac-4f73-aebb-1e37e059bb94.png)

3.  Копируем с компакт диска загрузчик bootmgr.

![image](https://user-images.githubusercontent.com/38715692/229349773-f962a6dc-09d8-41b6-80ec-ee039f4867cc.png)

4.  Запускаем утилиту BootRec с параметрами /fixboot, /fixmbr, /rebuild

![image](https://user-images.githubusercontent.com/38715692/229349780-1646f1e2-390a-4ecf-9649-7a4c56d5b3da.png)

5.  Перезагружаемся, готово!

