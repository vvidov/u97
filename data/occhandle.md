[📋 Table of Contents](../toc.md)

---

# $occhandle

Return the handle of the current occurrence of the requested entity. 

$occhandle {(_Entity_)} 

## Parameters

_Entity_ entity name; can be a literal name, string, variable, function, parameter, or indirect reference to a field. If omitted, the current entity is used. 

## Return Values

Table 1. Values returned in $occhandle Value  |  Meaning   
---|---  
""  | 

  * An error occurred. $procerror contains the exact error. 
  * _Entity_ is an incorrect entity 
  * There is no occurrence for the given entity with the name _Entity_. 
  * There are no public operations defined for the entity. If there are no public operations, no signature can be created for it. Without a signature, no handle can be returned; instead a NULL value is returned. 

>0  |  Handle of the current occurrence of the entity of _Entity_.   
  
Table 2. Values of $procerror Commonly Returned Following $occhandleValue |  Error constant  |  Meaning   
---|---|---  
-1101  |  UPROCERR_FIELD |  An incorrect field name was provided; either the field name is not valid syntactically or the field is not available in the component.   
-1102  |  UPROCERR_ENTITY |  The entity name provided is not a valid name or the entity is not painted on the component.   
  
## Use

Allowed in all Uniface component types.

**Subtopics**

  * $selected  
Built-in occurrence attribute that indicates whether the occurrence is selected. 

**Related Information**  

[$collhandle](collhandle.md "Return the handle of the specified entity.")

[$instancehandle](instancehandle.md "Return the handle of the requested instance.")