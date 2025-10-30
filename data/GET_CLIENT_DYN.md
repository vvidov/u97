[📋 Table of Contents](../toc.md)

---

# GET_CLIENT_DYN

Get dynamic information about a client registered with the Uniface Router.

operation GET_CLIENT_DYN  
params  
   string Host        : IN ; (C256)  
   numeric PID        : IN ; (I4)  
   boolean UpdateStatic : OUT ; (B2)  
   entity URCLIENTD.UROUTMON : OUT  
endparams

## Parameters

  * Hostclients host name (from the URCLIENTS entity). Mandatory.

  * PIDclients process ID. Mandatory.

  * UpdateStaticspecifies whether the last returned static clients view should be updated (TRUE) or not (FALSE). 

  * URCLIENTD.UROUTMONsingle occurrence of entity URCLIENTD.UROUTMON, containing client information.

Table 1. URCLIENTD.UROUTMON Entity Fieldname |  Packing Code |  Data Type |  Description  
---|---|---|---  
host |  C256 |  String |  Client's host / IP address: primary key field 1  
pid |  I4 |  Numeric |  Client's process ID: primary key field 2  
idle |  I4 |  Numeric |  Ticks idle  
idlepercent |  I1 |  Numeric |  Percentage idle  
busy |  I4 |  Numeric |  Ticks busy  
busypercent |  I1 |  Numeric |  Percentage busy  
wait |  I4 |  Numeric |  Ticks wait  
waitpercent |  I1 |  Numeric |  Percentage wait  
state |  C1 |  String |  B = busy, I=idle, W=wait  
srvust |  C20 |  String |  Current or last server's UST  
srvustque |  I2 |  Numeric |  Position in server UST wait queue  
srvid |  I4 |  Numeric |  Current or last server's server ID  
srvidque |  I2 |  Numeric |  Position in server ID wait queue  
  
## Return Values

If successful, $status is set to the number (zero or 1) of returned URCLIENTD occurrences. A return of zero must be considered an error and a reason to update the static clients view if a host name and process ID were supplied from it. For more information, see [GET_CLIENTS](GET_CLIENTS.md "Get static information about clients registered with the Uniface Router.")..

Otherwise, see [Table 1. Uniface Router Monitor Operation Return Codes](UROUTMON_875FBCE5525ACB3014071A297A762B4D.html#concept_875FBCE5525ACB3014071A297A762B4D__table_7312F41A29EF37D0365C2D70280D8DC1).

## Use

Allowed in all Uniface component types. 

## Description

The GET_CLIENT_DYN operation gets dynamic information about a client, identified by its host name and process ID, that is registered with the Uniface Router.