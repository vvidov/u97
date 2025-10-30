[📋 Table of Contents](../toc.md)

---

# $hits

Return the number of occurrences in the hitlist. 

$hits{(Entity)} 

## Parameters

Entityentity name; optional; can be a literal name, a string, or a variable, function, parameter, or indirect reference to a field containing the name. If omitted, the current entity is used. 

## Return Values

  * Total number of occurrences in the hitlist. 

  * An empty string ("") if an error occurred. $procerror contains a negative value that identifies the exact error.

Table 1. Values of $procerror Commonly Returned Following $hitsValue  |  Error constant  |  Meaning   
---|---|---  
 |  <UIOSERR_*> (-2 through -12)  |  Errors during database I/O.   
 |  <UNETERR_*> (-16 through -30)  |  Errors during network I/O.   
-1102  |  <UPROCERR_ENTITY> |  The entity name provided is not a valid name or the entity is not painted on the component.   
  
## Use

Allowed in all Uniface component types.

## Description

If the DBMS you are accessing supports a stepped hitlist, any performance benefits derived from use of the stepped hitlist are lost when you use $hits, since building the complete hitlist can be quite time-consuming. 

Table 2. Statements that change $hits Event  |  Action   
---|---  
clear |  Sets $hits to 0.   
release |  Sets $hits to 0.   
discard |  Reduces $hits by the number of discarded occurrences.   
  
The following example shows an Execute Proc code for an index type of form. This Proc code copies a value into the form which defines a profile, then retrieves all the companies which match that profile. The assignment statement copies the total number of hits which match the profile to a dummy field in the trailer frame on the form: 

    ; trigger: Execute
    
    COMPNAME = $1
    retrieve
    if ($status < 0)
       message "Retrieve error"
       exit (0)
    endif
    TOTSEL.TRAILER = $hits(COMPANY)
    display COMPNAME

**Related Information**  

lookup

retrieve

setocc

[$curhits](curhits.md "Return the number of occurrences currently in the hitlist.")

[$dbocc](dbocc.md "Return the sequence number of the current occurrence within the set of occurrences retrieved from the database.")