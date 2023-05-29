### Scoped Send Connector

By default, Send Connectors are used by all the Exchange servers in the entire AD forest, and are used in routing decisions.

However, we can limit a send connector’s scope so that it is only visible to other Exchange servers in the same AD site. The send connector is invisible to Exchange servers in other AD sites, and is not used in their routing decisions. A send connector that is restricted in this way is said to be scoped.