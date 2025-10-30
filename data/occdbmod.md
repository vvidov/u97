[📋 Table of Contents](../toc.md)

---

# $occdbmod

Return the modification status of a database occurrence. 

$occdbmod{(Entity)} 

## Parameters

_Entity_ entity name; can be a literal name, string, variable, function, parameter, or indirect reference to a field. If omitted, the current entity is used. 

## Return Values

Table 1. Values returned in $occdbmod Value  |  Meaning   
---|---  
""  | Entity does not exist or is not painted on the component.   
0  | In the following cases: 

  * No modifications have been made to database fields in the occurrence. 
  * No entities are painted on the component. 

1  | In the following cases: 

  * A field in the occurrence that is defined as being a database field has been modified. 
  * The current occurrence is a database occurrence that has been removed. 

## Use

Allowed in form and service components (and in report components that are not self-contained). 

## Description

$occdbmod is an occurrence-level function that tests whether any database field in the current occurrence has been modified. Non-database model fields and dummy fields do not affect $occdbmod. 

Events that cause a field to modified include: 

  * The user entering a retrieve profile in an empty field. (This means that $occdbmod can be set to 1 before a retrieve has been performed.) 

  * The user changing the value of data that has been retrieved. 

  * Modification of a non-database field made by a Proc assignment (=) without the /init switch. 

(You could consider $occdbmod to be the inclusive OR of the values of the $fielddbmod functions for all database fields in the occurrence.) 

**Related Information**  

[$fielddbmod](fielddbmod.md "Return the modification status of a database field.")

[$fieldmod](fieldmod.md "Return the modification status of a field.")

[$instancemod](instancemod.md "Return the modification status of data in the current component instance.")

[$instancedbmod](instancedbmod.md "Return the modification status of database fields in the current component instance.")

$occmod