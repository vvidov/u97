[📋 Table of Contents](../toc.md)

---

# $totdbocc

Return the number of occurrences of the entity that have been retrieved from a database. 

$totdbocc {( Entity)} 

## Parameters

_Entity_ entity name; can be a literal name, string, variable, function, parameter, or indirect reference to a field. If omitted, the current entity is used. 

## Return Values

Table 1. Values returned in $totdbocc Value  |  Meaning   
---|---  
""  | An error occurred. $procerror contains the exact error.   
>0  |  Total number of occurrences of the specified entity currently fetched from the database.   
  
Table 2. Values of $procerror Commonly Returned Following $totdboccValue  | Error constant | Meaning  
---|---|---  
-1102  |  <UPROCERR_ENTITY> |  The entity name provided is not a valid name or the entity is not painted on the component.   
  
## Use

Allowed in all Uniface component types.

## Description

The following events affect the value of $totdbocc: 

  * read adds 1 to $totdbocc

  * discard reduces $totdbocc if a database occurrence is discarded 

  * clear sets $totdbocc to 0 

The value of $totdbocc equals $hits only when all the occurrences in the hitlist have been read. 

## Example: Calculating Entered but Unstored Occurrences 

In the following example, the number of occurrences in the component is compared with the number of occurrences in the database. If there are more occurrences in the component, the Proc code assumes that occurrences have been added to the component structure. The number of database occurrences is subtracted from the number of component occurrences, and the result is inserted into a message sent to the user: 

    ; Detail trigger
    if ($totocc > $totdbocc)
       $1 = ($totocc - $totdbocc)
       message "%%$1 customer(s)%%% have been added"
    endif

**Related Information**  

[$curhits](curhits.md "Return the number of occurrences currently in the hitlist.")

[$hits](hits.md "Return the number of occurrences in the hitlist.")

$totocc