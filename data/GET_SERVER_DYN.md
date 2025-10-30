[📋 Table of Contents](../toc.md)

---

# GET_SERVER_DYN

Get dynamic information about a server registered with the Uniface Router.

operation GET_SERVER_DYN  
params  
   numeric Srvid       : IN ;  (I4)  
   boolean Updatestatic : OUT ;  (B2)  
   entity URSERVERD.UROUTMON : OUT  
endparams

## Parameters

  * Srvid (mandatory) is the servers ID (from the URSERVERS entity)

  * Updatestaticspecifies whether the last returned static servers view should be updated (TRUE) or not (FALSE). 

  * URSERVERD.UROUTMONsingle occurrence of entity URSERVERD.UROUTMON, containing server information.

Table 1. URSERVERD.UROUTMON Entity Fieldname |  Packing Code |  Data Type  |  Description  
---|---|---|---  
srvid |  I4 |  Numeric |  Unique server identification, primary key  
idle |  I4 |  Numeric |  Ticks since last request  
idlepercent |  I1 |  Numeric |  Percentage idle  
busy |  I4 |  Numeric |  Ticks in request  
busypercent |  I1 |  Numeric |  Percentage busy  
requests |  I4 |  Numeric |  Number of requests handled  
srvque |  I2 |  Numeric |  Server queue  
ustque |  I2 |  Numeric |  UST queue  
state |  C3 |  String |  I=idle or B=busy, L=locked or C=has context, S=starting or E=exiting  e.g. ILE  
clthost |  C256 |  String |  Host and IP address of last or current client served  
cltpid |  I4 |  Numeric |  Process ID of last or current client served  
transaction |  I4 |  Numeric |  Transaction number when locked  
  
## Return Values

If successful, $status is set to the number (zero or 1) of returned USERVERD occurrences. A return of zero must be considered an error and a reason to update the static servers view if the server ID was supplied from it. For more information, see [GET_SERVERS](GET_SERVERS.md "Get static information about servers registered with the Uniface Router.")..

Otherwise, see [Table 1. Uniface Router Monitor Operation Return Codes](UROUTMON_875FBCE5525ACB3014071A297A762B4D.html#concept_875FBCE5525ACB3014071A297A762B4D__table_7312F41A29EF37D0365C2D70280D8DC1).

## Use

Allowed in all Uniface component types. 

## Description

The GET_SERVER_DYN operation gets dynamic information about a server, identified by its server ID, that is registered with the Uniface Router.