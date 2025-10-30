[📋 Table of Contents](../toc.md)

---

# $dbocc

Return the sequence number of the current occurrence within the set of occurrences retrieved from the database.

$dbocc{(_Entity_)} 

## Parameters

_Entity_ name of the entity; can be a liternal name, a string, or a variable, function, parameter, or field reference. If omitted, the current entity is used. 

## Return Values

Table 1. Values Returned by $dbocc Value  |  Meaning   
---|---  
>0  |  The sequence number of the current or specified _Entity_ in the database.   
0  |  The current occurrence has not been retrieved from the database (it has been entered by the user, but not stored yet).   
""  |  An error occurred. $procerror contains a negative value that identifies the exact error.  
  
Table 2. Values of $procerror Commonly Returned Following $dboccValue  |  Error constant  |  Meaning   
---|---|---  
-1102  |  UPROCERR_ENTITY  |  The entity name provided is not a valid name or the entity is not painted on the component.   
  
## Use

Allowed in form, service, session service, entity service, and report components. 

## Description

The function $dbocc returns the sequence number of the current occurrence within the set of occurrences that are connected to the database. The following events affect the value of $dbocc: 

Table 3. Statements and Events that Change $dbocc Event  |  Action  |  Discussion   
---|---|---  
discard  |  Reduces $dbocc.  |  By the number of discarded database occurrences.   
read  |  Adds 1 to $dbocc.  |    
retrieve  |  Sets $dbocc to 1.  |    
store  |  Increases $dbocc.  |  If non-database occurrences are stored.   
No change  |  If no non-database occurrences are stored.   
^NEXT_OCC  |  No change.  |  Causes the Read trigger to be activated if the next occurrence is not yet in the component.   
^PREV_OCC  |  No change.  |  Causes the Read trigger to be activated if the previous occurrence is not yet in the component.   
  
After a store (and commit) any newly-created occurrences are connected to the database and considered to be database occurrences, so $dbocc adds the occurrence to the list and returns its sequence number in that list of connected occurrences. After a rollback, any new occurrences are not committed and therefore not connected to the database. 

Contrast this with the value returned by $curocc, that is, the sequence number of an occurrence in the component. The function $dbocc can be used to check whether an occurrence was retrieved from a database or entered by the user. 

The following example displays the sequence number in the database, if the occurrence is in the database: 

    ; trigger: Occurrence Gets Focus
    
    if ($dbocc > 0)
       message "On DBMS occurrence %%$dbocc"
    endif

## Example: $dbocc = 0 

The following example logs information about which user updated or created a particular occurrence. The value of $dbocc is used to determine whether the occurrence is newly created, or has been retrieved from a database. 

    ; trigger: Write
    
    if ($dbocc = 0)
       CREATED_BY = $user
       CREATED_DATE = $date
    else
       UPDATED_BY = $user
    endif
    write

**Related Information**  

write

[$curocc](curocc.md "Return the sequence number of the current occurrence in the hitlist.")

Write

Write Up