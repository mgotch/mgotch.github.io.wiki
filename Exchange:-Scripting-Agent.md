[Cmdlet extension agents](https://learn.microsoft.com/en-us/exchange/cmdlet-extension-agents-exchange-2013-help)

# Scripting Agent

Включается глобально для всей организации Exchange, необходимо разместить файл ScriptingAgentConfig.xml до включения.
```powershell
# Статус 
Get-CmdletExtensionAgent|ft Name, Priority, Enabled 
#Включить 
Enable-CmdletExtensionAgent "Scripting Agent" 
#Отключить:
Disable-CmdletExtensionAgent "Scripting Agent"
```
## Параметры

### $succeeded 
статус выполнения командлета
Если необходимо выполнять действия только при успешном результате, используется конструкция
`if($succeeded) {}`

### $provisioningHandler

Структура объекта:
```yaml
TaskName                : Enable-Mailbox
LogMessage              : Microsoft.Exchange.Configuration.Tasks.LogMessageDelegate
WriteError              : Microsoft.Exchange.Configuration.Tasks.WriteErrorDelegate
UserScope               : Microsoft.Exchange.Provisioning.UserScope
UserSpecifiedParameters : {Identity}
ProvisioningCache       : Microsoft.Exchange.Data.Directory.ProvisioningCache.ProvisioningCache
```
#### TaskName 
Имя командлета, вызвавшего обработку (обработка может срабатывать на несколько командлетов - `<Feature Name="WelcomeEmail" Cmdlets="New-Mailbox,Enable-Mailbox">`)
#### UserScope 
DN пользователя, запустившего командлет
#### UserSpecifiedParameters 
Имена и значения параметров, переданных в командлет 
`$provisioningHandler.UserSpecifiedParameters|fl|out-file -Append $logpath`

Переменные не сохраняются между сессиями, можно их не удалять (remove-variable).

http://www.alexxhost.ru/2011/05/scripting-agents-cmdlet-extension.html

https://habr.com/ru/sandbox/86137/