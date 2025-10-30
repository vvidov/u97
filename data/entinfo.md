[📋 Table of Contents](../toc.md)

---

# $entinfo

Return information about an entity. 

$entinfo(Entity, Topic)

## Parameters

  * _Entity_ entity name; can be a literal name, string, variable, function, parameter, or indirect reference to a field. 

  * _Topic_ valid topic name (see _Return values_); can be a string, or a field (or indirect reference to a field), a variable, or a function that evaluates to a string. The topic name is not case-sensitive; you can use uppercase or lowercase letters, or any combination of these, to increase readability. 

## Return Values

Table 1. Values Returned by $entinfo per Topic Topic  |  Return value   
---|---  
DATAACCESS |  Letter D or E, indicating whether the Data Access property of the entity is set to DBMS Path ("D") or Entity Service ("E")  
DBMSPATH |  The three-letter path abbreviation for the DBMS path assigned to _Entity_ in the application model (for example "ORA" or "IDF") or the string "Not in Database" if _Entity_ is defined as Not in Database.   
INNER |  A list of entities painted directly inside _Entity_. An empty string ("") is returned if there are no inner entities.   
OBJECTSERVICE |  The entity service name defined for the requested object Entity. An empty string ("") is returned if Entity is not an object entity.   
OUTER |  The name of the outer entity. An empty string ("") is returned if _Entity_ is the outer entity.  This replaces the function $outer.   
PAINTEDFIELDS |  A list of fields painted within this entity.   
SUPERTYPE |  The name of the supertype entity for _Entity_. An empty string ("") is returned if there is no supertype (that is, _Entity_ is the supertype.)   
  
An empty string ("") is returned if an error occurred, in which case, $procerror contains a negative value that identifies the exact error. 

Table 2. Values of $procerror Commonly Returned Following $entinfo Value  |  Error constant  |  Meaning   
---|---|---  
-1102  |  UPROCERR_ENTITY |  The entity name provided is not a valid name or the entity is not painted on the component.   
-1110  |  UPROCERR_TOPIC |  Topic name not known.   
  
## Use

Allowed in form, service, session service, entity service, and report components. 

## Description

The $entinfo function is especially useful in writing generalized operations and global Procs where the information needs to be determined at run time rather than built into the component. 

## Example: Setting Field Colors of the Current Entity 

The following example sets the color for all painted fields of the current entity to yellow letters on a purple background. 

     operation MAKE_COLORFUL
    variables
       string LIST_OF_FIELDS
       string FIELD
    endvariables
    
    LIST_OF_FIELDS = $entinfo($entname, "PAINTEDFIELDS")
    while (LIST_OF_FIELDS != "")
       getitem FIELD, LIST_OF_FIELDS, -1
       ; give this field bright colors
       fieldvideo FIELD, "COL=53"
       delitem LIST_OF_FIELDS, -1
    endwhile
    end