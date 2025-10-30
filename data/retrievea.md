[📋 Table of Contents](../toc.md)

---

# retrieve/a

Retrieve multiple additional occurrences of the specified entity without discarding the hitlist. 

retrieve/a {Entity} 

## Switches

/auses the current occurrence of Entity as a profile to retrieve multiple occurrences matching that profile statement. It is an extension of the retrieve/x statement. 

## Parameters

Entityentity for which additional occurrences are to be retrieved. Can be a string, or a field, variable, function, or parameter that evaluates to a string containing the entity name. If omitted, the current entity is used. 

## Return Values

Table 1. Values returned in $statusValue | Meaning  
---|---  
<0 | An error occurred. $procerror contains the exact error.  Since retrieve/a can activate Read triggers, the values in $status and $procerror after retrieve/a might have been set by the Proc code in the Read trigger. Keep this in mind when testing following a retrieve/a statement.   
>0 | Success. Number of occurrences that match the retrieve/a profile occurrence.  
  
Table 2. Values commonly returned by $procerror following retrieve/a Value  |  Error constant  |  Meaning   
---|---|---  
-2 through -12 |  <UIOSERR_*> ()  |  Errors during database I/O.   
-16 through -3 |  <UNETERR_*> (0)  |  Errors during network I/O.   
-1102  |  <UPROCERR_ENTITY> |  The entity name provided is not a valid name or the entity is not painted on the component.   
  
## Use

Allowed in all Uniface component types.

## Description

When using the retrieve/a statement, you need to create a separate occurrence for the new retrieve profile. 

Uniface searches for the occurrence in the following way: 

  1. If the currently active hitlist is stepped and not yet completed, it is completed first. 

  2. A where clause is generated based on the retrieve profile (the current occurrence of Entity). A database query for retrieving multiple records is executed. 

  3. The hits from the new hitlist returned by the DBMS are added to the existing hitlist. 

  4. The retrieve profile occurrence is deleted. 

  5. The extended hitlist is completed if it was stepped. 

  6. Duplicate entries from the hitlist are removed. 

  7. The first newly added occurrence is loaded. 

The following example retrieves occurrences with a new profile using retrieve/a : 

    clear
    PK = 1
    retrieve
    creocc ; create occurrence for profile
    PK = ">10"
    retrieve/a ; retrieve

**Related Information**  

[lookup](lookup.md "Count the number of occurrences that match the current profile.")

retrieve

retrieve/x

retrieve/o

[Leave Modified Key](LeaveModifiedKey.md "Location for handling the processing that should occur after a key \(especially a compound key\) of an occurrence is modified.")