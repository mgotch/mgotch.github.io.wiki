1) Загружаемся с диска Windows 7.
2) На первом экране нажимаем SHIFT-F10, откроется командная строка
3) Создаем VHD файл и монтируем его
```
diskpart
create vdisk file=c:win7.vhd type=fixed maximum=16000
select vdisk file=c:win7.vhd
attach vdisk
```
![image](https://user-images.githubusercontent.com/38715692/229348600-99c497a1-b6f1-4920-a753-7152ef2d4c90.png)

4) Ставим в подмонтированный диск Windows 7.

В нижней части экрана появится предупреждение — «Windows can’t be installed to this disk». Это сообщение можно игнорировать.

![image](https://user-images.githubusercontent.com/38715692/229348615-08355858-a7cf-4591-88b8-22077c730b08.png)

Windows 7 сама установит новый загрузчик и добавит дополнительную запись для загрузки с VHD.
Точно так же мне удалось установить в VHD и Windows Server 2008 R2 x64.
![image](https://user-images.githubusercontent.com/38715692/229348636-5e5855b0-e931-4ae5-80e0-6b49a08a2772.png)
