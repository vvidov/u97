[📋 Table of Contents](../toc.md)

---

# GET_SERVERS

Get static information about servers registered with the Uniface Router.

operation GET_SERVERS  
params  
   string Using : IN ; (C1)  
   string Host  : IN ; (C256)  
   string User  : IN ; (C40)  
   string UST  : IN ; (C20)  
   entity URSERVERS.UROUTMON : OUTendparams  

## Parameters

  * Usingcode indicating how the servers are identified; one of: 

    * S for servers with the specified host name, UST, and/or user name 
    * C for servers used by clients with the specified host name, UST, and/or user name
  * Hosthost name of the client or server

  * Useruser name of the client or server

  * USTUniface Server Type (UST) of the client or server

  * URSERVERS.UROUTMONmultiple occurrences of entity URSERVERS.UROUTMON, containing server information.

Table 1. URSERVERS.UROUTMON Entity Fieldname  |  Packing Code |  Data Type |  Description  
---|---|---|---  
srvid |  I4  |  Numeric |  Unique server identification, primary key   
pid |  I4 |  Numeric |  Server process identification   
ust |  C20 |  String |  Uniface server type (UST)  
user |  C40  |  String |  O/S user name   
host |  C256  |  String |  Host name / IP address   
startstamp |  E5 |  Datetime |  Server started at dd-mmm-yyyy hh:mm:ss   
connet |  C3  |  String |  Connection network to Uniface Router (e.g. TCP)  
conaddr |  C8  |  String |  Connection address on Uniface Router (e.g. the port number)   
server |  C80  |  String |  Server or hop or 'Any' server, for example: ora:|u|p /ex /su or tcp:h|u|p or ANY  
maxsrv |  I2  |  Numeric |  Maximum servers for this UST   
maxidle |  I2  |  Numeric |  Maximum idle time, in seconds, for this UST   
maxreq |  I4  |  Numeric |  Maximum number of requests for this UST   
  
The order of servers is undefined. The selection criteria Host, User and/or UST, if present, are combined (using logical AND) and applied to running servers or clients to select the list of servers.

## Return Values

If successful, $status is set to the number (>=0) of returned USERVERS occurrences. Otherwise, see [Table 1. Uniface Router Monitor Operation Return Codes](UROUTMON_875FBCE5525ACB3014071A297A762B4D.html#concept_875FBCE5525ACB3014071A297A762B4D__table_7312F41A29EF37D0365C2D70280D8DC1).

## Use

Allowed in all Uniface component types. 

## Description

The GET_SERVERS operation gets static information about servers registered with the Uniface Router.