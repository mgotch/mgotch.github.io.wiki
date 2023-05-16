Kaspersky Enterprise Security при категоризации файла использует метаинформацию (file version info) из ресурсов файла и информацию о подписи только если можно доверять этому файлу - файл имеет Trusted статус по KSN (не истекшую подпись), которая в свою очередь является одной из двух:
- супердоверенной (ExplicitTrusted)
- доверенной (Trusted) по базе certdb

Trusted статус по System Store операционной системы не является основанием доверять файлу.

Если сертификаты уже установлены в систему (Local Computer account), то можно в UI KES использовать настройки политики "Threats and Exclusions -> Trusted system certificate store" и превратить подпись в супердоверенную. Для этого необходимо выбрать в политике в качестве доверенного то хранилище, в которое установлен сертификат корпоративный сертификат (например Enterprise Trust или Trusted Publishers).

Для подписи исполняемых файлов рекомендуется утилита [Ksign](https://www.ksoftware.net/ksign_installer3.exe) – она штампует время подписи, а штатная утилита Microsoft [signtool](https://learn.microsoft.com/ru-ru/windows/win32/seccrypto/signtool) – нет. 