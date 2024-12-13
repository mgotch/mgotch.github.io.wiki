KB https://support.docuware.com/en-us/knowledgebase/article/KBA-35434

После удаления WSUS в конфигурации IIS  остаётся ссылка на модуль HTTP-компресии WSUS suscomp.dll

Удалить строку из файла `C:\Windows\System32\inetsrv\config\applicationHost.config`:
```
<scheme name="xpress" doStaticCompression="false" doDynamicCompression="true" 
dll="C:\Program Files\Update Services\WebServices\suscomp.dll" staticCompressionLevel="10" dynamicCompressionLevel="0" />```
