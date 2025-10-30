[📋 Table of Contents](../toc.md)

---

# $collhandle

Return the handle of the specified entity. 

$collhandle({Entity})

## Parameters

  * _Entity_ entity name; can be a literal name, string, variable, function, parameter, or indirect reference to a field. If omitted, the current entity is used. 

## Return Values

  * Handle of the specified entity. 

  * NULL handle if an error occurs, or in the following circumstances: 

    * Entity is an incorrect entity. 

    * No occurrence for the given entity with the name Entity. 

    * No public operations defined for the entity. If there are no public operations, no signature can be created for it. Without a signature, no handle can be returned; instead a NULL value is returned. 

If an error occurs, $procerror contains a negative value that identifies the exact error.

Table 1. Values of $procerror Commonly Returned Following $collhandle Value |  Error constant  |  Meaning   
---|---|---  
-1102  |  UPROCERR_ENTITY  |  The entity name provided is not a valid name or the entity is not painted on the component.   
  
## Use

Allowed in all Uniface component types.

**Subtopics**

  * [$clearselection](clearselection.md)  
Built-in entity operation that clears the $selected attribute of all occurrences of the entity.
  * $selectedoccs  
Built-in entity attribute that contains a Struct of handles to occurrences that have been selected. 

**Related Information**  

Handles

Collection Operations

$occhandle

$instancehandle