[📋 Table of Contents](../toc.md)

---

# $foreign

Return a value that indicates whether the entity is painted as an up entity. 

$foreign{(Entity)} 

## Parameters

Entityentity name; optional; can be a literal name, a string, or a variable, function, parameter, or indirect reference to a field containing the name. If omitted, the current entity is used. 

## Return Values

Table 1. Values returned by $foreignValue  |  Meaning   
---|---  
1  | _Entity_ is painted as an up (foreign) entity.   
0  | _Entity_ is not painted as an up entity.   
""  |  An error occurred   
  
If an error occurs, $procerror contains a negative value that identifies the exact error.

Table 2. Values of $procerror Commonly Returned Following $foreignValue  |  Error constant  |  Meaning   
---|---|---  
-1102  |  <UPROCERR_ENTITY> |  The entity name provided is not a valid name or the entity is not painted on the component.   
  
## Use

Allowed in all Uniface component types.

## Description

The $foreign function returns an indication if the specified entity is painted as an up (or foreign) entity. 

It is useful in the application model definition for the Read trigger of an entity, since it allows you to determine at run time how the entity is painted on the current form. 

The $foreign function can be used in application model Read triggers to specify different actions depending on how the entity was painted on the form. In the following example, if the entity is not painted as an up entity, the u_where clause ensures that all the occurrences where EXPIRATION_DATE is today or later are read. If the entity is painted as an up entity, the unqualified read statement ensures that only the single matching occurrence is read. 

    ; trigger: Read
    
    if ($foreign = 0)
       read u_where (EXPIRATION_DATE >= $date)
    else
       read
    endif

**Related Information**  

read

u_where