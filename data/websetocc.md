[📋 Table of Contents](../toc.md)

---

# websetocc

Get a list of entity name and occurrence id from httprequestparams channel of $webinfo, and set the current occurrence according this list.

websetocc

## Return Values

Value |  Meaning  
---|---  
0 |  Current occurrence has been successfully set.  
<0 |  An error occurred. $procerror contains the exact error.   
  
Table 1. Values Commonly Returned by $procerror Value |  Error constant |  Meaning  
---|---|---  
-1 |  <UGENERR_ERROR> |  An error occurred. Entity is the outer entity of a Record component.   
-1102  |  UPROCERR_ENTITY> |  The entity name provided is not a valid name or the entity is not painted on the component.   
-1133  |  <UPROCERR_OCC_NOT_FOUND> |  Occurrence could not be found   
  
## Use

Allowed in static and dynamic server page components.

## Description

The websetocc statement is similar to setocc, but it sets the occurrence based on an ID instead of on hit list position.

Before using websetocc, a parameter list of entity names and occurrence IDs must be set in the channel $webinfo("httprequestparams").

The format of this list should satisfy the following, where E0En is a nested entity list in which E0 is the top outer entity, and E1 through En are sequentially nested inner entities. 

  * For any number Num, where 0<=Num<=n, the parameter pair of entity.Num=EntityNameNum;occid.Num=EntityNameNumOccID specifies the current occurrence of entity EntityNameNum; 

  * websetocc will set the current occurrence following the order of index Num from 0 to n. 

$webinfo("httprequestparams") contains the following parameter list for for nested entities ORDER (outer) and ORDERLINE (inner):

     entity.0=ORDER.BOOKSTORE;occid.0=???;entity.1=ORDERLINE.BOOKSTORE;occid.1=???

You can use the following Proc to set the current occurrence after reconnect:

     reconnect/readcheck
    websetocc

Table 2. History Version |  Change  
---|---  
9.4.01 |  Introduced  

**Related Information**  

[$webinfo](webinfo.md "Return or set information about the current web request.")

[$webinfo: HTTP Header and Request Channels](webinfo_HttpHeaders.md "Use the HTTPRESPONSEHEADERSand HTTPREQUESTHEADERS channels of $webinfo to transfer HTTP protocol information between a browser and a server. The HTTPREQUESTPARAMS channel is used as input for the websetocc statement.")