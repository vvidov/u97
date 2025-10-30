[📋 Table of Contents](../toc.md)

---

# getMessage()

Get the timer message from the UTIMER component. 

operation getMessage  
params  
   string MsgDestination : OUT  
   string MsgId          : OUT  
   string MsgData        : OUT  
endparams

## Parameters

  * MsgDestinationpath to the component instance to which the message is sent. 

  * MsgIdmessage ID of the message that is sent to the component. 

  * MsgDatamessage data that is sent to the component. 

## Return Values

The value returned in $status is always 0. 

## Use

Allowed in all Uniface component types. 

## Description

The getNessage() operation gets the message from the current instance of the UTIMER component for the given destination component instance.