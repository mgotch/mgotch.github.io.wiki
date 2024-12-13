### Scoped Send Connector

By default, Send Connectors are used by all the Exchange servers in the entire AD forest, and are used in routing decisions.

However, we can limit a send connector’s scope so that it is only visible to other Exchange servers in the same AD site. The send connector is invisible to Exchange servers in other AD sites, and is not used in their routing decisions. A send connector that is restricted in this way is said to be scoped.

### Routing table logging
[Configure routing table logging](https://learn.microsoft.com/en-us/exchange/configure-routing-table-logging-exchange-2013-help)  
` Set-TransportService Mailbox01 -RoutingTableLogPath "D:\Routing Table Log" -RoutingTableLogMaxDirectorySize 70MB -RoutingTableLogMaxAge 45.00:00:00 `