https://learn.microsoft.com/en-us/troubleshoot/windows-server/identity/information-lingering-objects 
https://techcommunity.microsoft.com/t5/ask-the-directory-services-team/remove-lingering-objects-that-cause-ad-replication-error-8606/ba-p/400292  
https://learn.microsoft.com/en-us/troubleshoot/windows-server/identity/active-directory-replication-event-id-1388-1988  
http://aka.ms/MSFTLoL

Lingering objects are objects in AD than have been created, replicated, deleted, and then garbage collected on at least the DC that originated the deletion but still exist as live objects on one or more DCs in the same forest. 

Lingering objects can occur if a domain controller does not replicate for an interval of time that is longer than the tombstone lifetime (TSL). The domain controller then reconnects to the replication topology. Because the domain controller is offline during the time that the tombstone is alive, the domain controller never receives replication of the tombstone.

* Long-term replication failures
* Time jumps
* USN Rollbacks

Active Directory logs an array of events and replication status codes when lingering objects are detected. It is important to note that **while errors appear on the destination DC, it is the source DC being replicated** from that contains the lingering object that is blocking replication

`Repadmin /removelingeringobjects <DNS DC_with_the_object> <guid DC_without_the_object> <Naming Context> /ADVISORY_MODE`