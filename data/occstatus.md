[📋 Table of Contents](../toc.md)

---

# $occstatus

Return or set the reconnect status for each disconnected occurrence in a component.

$occstatus(EntityName)

$occstatus(EntityName) = ReconnectStatus

## Parameters

  * EntityNamename of an entity 

  * ReconnectStatusoccurrence modification status to be used by reconnect or retrieve/reconnect when reconnecting the disconnected occurence. 

## Return Values

Table 1. Values returned in $occstatus Value  |  Meaning   
---|---  
"" |  $occstatus has not been set. This can mean one of the following: 

  * No modification status in the disconnected record set; xmlload, webload, or structToComponent could not set a value for $occstatus when it created the occurrence. 
  * Occurrence was not created , and has not had $occstatus set in Proc. 
  * $occstatus has been set to "" in Proc. 

"est" |  Occurrence exists in the database   
"mod" |  Occurrence exists in the database and has been modified  
"new" |  Occurrence is newit does not exist in the database, or the occurrence originates from a non-database entity   
"del" |  Occurrence is marked for deletion.   
  
![Caution icon](../images/caution_icon.jpg)Caution:

Never attempt to remove occurrences by setting $occstatus to "del"; use remocc instead. 

## Use

Allowed in all Uniface component types.

## Description

The $occstatus function allows you to get or set the reconnect status for each disconnected occurrence in the component. 

The Proc statements xmload, webload, and structToComponent assign a value to $occstatus based on reconnect metadata in the incoming data stream. 

The Prc statements xmlsave, websave, and componentToStruct use the value of $occstatus, if available, to set the value of the modification status in outgoing data streams. 

![Note icon](../images/note_icon.gif)Note: Although you are allowed to set $occstatus to a specific ReconnectStatus, you are strongly advised not to do so, because Uniface calculates its value.

After a reconnect statement, $occstatus is empty. Use $occmod, $occdel, and $storetype to determine the modification state of occurrences.

**Related Information**  

Proc for Disconnected Record Sets

Occurrence Metadata

Reconnect Process

retrieve