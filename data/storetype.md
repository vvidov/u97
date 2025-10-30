[📋 Table of Contents](../toc.md)

---

# $storetype

Return the type of update for the current occurrence. 

$storetype {(Entity)} 

## Parameters

Entityentity name; can be a literal name, string, variable, function, parameter, or indirect reference to a field. If omitted, the current entity is used. 

## Return Values

The following values are returned prior to the execution of the write statement in the Write trigger: 

Table 1. Values returned by $storetypeValue  | Meaning  
---|---  
1  |  The occurrence will be inserted in the database.   
0  |  The occurrence will be updated in the database.   
""  |  An error occurred. procerror  contains a negative value that identifies the exact error.  
  
Table 2. Values of $procerror Commonly Returned Following $storetypeValue  | Error constant | Meaning  
---|---|---  
-1102  |  <UPROCERR_ENTITY> |  The entity name provided is not a valid name or the entity is not painted on the component.   
  
## Use

Allowed only in the Write trigger in form, service, and report components. 

## Description

The function $storetype indicates the type of update of the current occurrence in the specified entity. Events that affect the value of $storetype are shown in the following table: 

Table 3. Statements that change $storetype Event |  Action  
---|---  
creocc |  Sets $storetype to 1.   
release/mod |  Sets $storetype to 1.   
retrieve |  Sets $storetype to 0.   
^ADD_OCC  |  Sets $storetype to 1.   
  
The value of $storetype is reset to 0 immediately following a write statement in the Write trigger. 

## Example: Logging Modification Information About Occurrences 

The following example uses the $storetype function in the Write trigger to determine whether an occurrence is being inserted or updated. If it is being updated, the occurrence already exists; if it is being inserted, the occurrence must be a new one. The example logs information about which user updated or created a particular occurrence. 

     ; trigger: Write
    
    if ($storetype = 1)
       putmess "new occurence"
       CREATED_BY = $user
       CREATED_DATE = $date
    else
       UPDATED_BY = $user
       putmess "existing occurrence updated by %%$user%%%"
    endif
    write

Note that the same result can be achieved using $dbocc. 

**Related Information**  

write