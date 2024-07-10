\1 \2 \3 - Zabbix group number  
$1 $2 $3 - Grafana group number

\s - space  
?: - non capturing group

```
(<br><hr><H3>(?:Активно|Активен)\s)(.*)(\s(?:пользователь|пользователей|пользователя)\s<\/H3>)

(^{)((?:\n|.)*)(}$)
```