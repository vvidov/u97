[📋 Table of Contents](../toc.md)

---

# $curhits

Return the number of occurrences currently in the hitlist. 

$curhits{(_Entity_)} 

## Parameters

  * _Entity_ entity name; can be a literal name, string, variable, function, parameter, or indirect reference to a field. If omitted, the current entity is used. 

## Return Values

Table 1. Values returned in $curhits Value  |  Meaning   
---|---  
"" | An error occurred. $procerror contains the exact error.   
<0  | Hitlist has been only partially built  
>0  | Number of occurrences in the hitlist.  
  
Table 2. Values of $procerror Commonly Returned Following $curhitsValue  |  Error constant  |  Meaning   
---|---|---  
-1102  |  <UPROCERR_ENTITY> |  The entity name provided is not a valid name or the entity is not painted on the component.   
  
## Use

Allowed in form, service, session service, entity service, and report components. 

## Description

The value of $curhits is negative if the hitlist has been partially built. This occurs when there can be further occurrences in the DBMS that match the retrieve profile but that are not yet in the hitlist. A partially built hitlist is called a 'stepped hitlist', since it is built in steps. Not all DBMSs support stepped hitlists, and those that do may not use the default value of ten occurrences in a step. To check whether your DBMS supports stepped hitlists, see the appropriate connector documentation. 

When only a partial hitlist is built, the values returned by $curhits can (at first) appear confusing. A partial hitlist is usually built in steps of ten occurrences. When the user inspects the first ten occurrences, $curhits is -10; the negative value indicates that there may be further occurrences to be fetched. After the user sees the eleventh occurrence, $curhits returns -20, because another set of ten occurrences has been added to the hitlist. $curhits continues to return -20, until the user inspects the twenty-first occurrence. At that point the next set of ten occurrences is fetched and $curhits returns -30. $curhits returns a positive value only when the complete hitlist has been built, and then the value is the same as $hits. (This process is illustrated in the table in the discussion of $totocc.) 

The performance benefits of using a stepped hitlist are lost if you use a function like $hits, which results in the complete hitlist being built. A complete hitlist is also built in response to the following commands: 

  * setocc _Entity_ ,-1 

  * creocc _Entity_ ,-1

  * The order by clause in a read statement (where the DBMS does not support this feature) 

For some DBMSs a stepped hitlist uses a dynamic size for each step. This is because the DBMS can select only all records with the same index value, not just some of them. So, if a retrieve profile specified all records with a foreign key greater than 20, for example, and the first 15 occurrences all have a foreign key of 21, the step size for the stepped hitlist is 15. This means that $curhits returns -15 (if the hitlist is only partially built). 

## Example: Displaying the Number of Items in the Hitlist

The following example displays the number of elements in the hitlist. If the value returned by $curhits is negative, the message includes the text 'so far'. Note the use of the flag $RETR$. This prevents the message from being displayed until after a retrieve has completed: 

    ; trigger: Retrieve
    $RETR$ = 1
    retrieve
    if ($curhits < 0)
       $1 = $curhits * -1
       message "%%$1 hits selected (so far)"
    else
       message "%%$hits occurrences retrieved"
    endif
    $RETR$ = 0

    ; trigger: <Read>
    read
    if ($RETR$ = 0)
       if ($curhits < 0)
          $1 = $curhits * -1
          message "%%$1 hits selected (so far)"
       else
          message "%%$hits occurrences retrieved"
       endif
    endif

**Related Information**  

creocc

read

setocc

$curocc

$dbocc

$hits

$totocc

$totdbocc

Database Connectors