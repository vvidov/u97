[📋 Table of Contents](../toc.md)

---

# moveocc

Move the field values of the current occurrence to another occurrence. 

moveocc Entity, OccurrenceNumber{, FieldList} 

moveocc/allfields Entity, OccurrenceNumber

## Switches

/allfieldsall the fields are copied. 

## Parameters

  * Entityentity name. Can be a string, or a field, variable, function, or parameter that evaluates to a string containing the name of the entity. It can also be an indirect reference to a field, where the target field evaluates to a string that contains the name of an entity. For example, $selectlist(@$1), where $1 contains "FLD1" and FLD1 contains "INVOICES". 

If the Entity argument is omitted, the current entity is used. 

  * FieldLista list of fields separated by a comma (,), which contains all fields to be moved to the specified occurrence. If no FieldList is provided, no fields are copied. 

  * OccurrenceNumbernumber of the occurrence to which the current occurrence of the fields in the FieldList will be moved. OccurrenceNumber should be a constant, or a field (or indirect reference to a field), a variable, or a function that can be converted to a whole (integer) number; the value will be truncated to form an integer. 

## Return Values

Table 1. Values returned in $statusValue | Description  
---|---  
<0 | An error occurred. $procerror contains the exact error.   
>=0 | Statement was successful. The exact number equals the sequence number of the new current occurrence.   
  
Table 2. Values returned by $procerror following moveocc Value  |  Error constant  |  Meaning   
---|---|---  
-1102  |  <UPROCERR_ENTITY> |  The entity name provided is not a valid name or the entity is not painted on the component.   
-1203  |  <UPROCERR_RANGE> |  Value out of range.   
-1101  |  <UPROCERR_FIELD> |  An incorrect field name was provided; either the field name is not valid syntactically or the field is not available in the component.   
|  <UVALERR_KEY_*> (-302, -303)  |  Key incorrect.   
  
## Use

Allowed in all Uniface component types except static and dynamic server pages.

## Description

The moveocc statement moves the fields of the current occurrence of Entity (whether they have been modified or not) that are specified in the FieldList to the target OccurrenceNumber. The target occurrence then becomes the new current occurrence and the old current occurrence is deleted. 

The Proc function $fieldmod is set to value 1 (modified) for all fields copied to the target occurrence. Other modification-related functions such as $occmod, $occdbmod, $instancemod, and $instancedbmod are set to 1 (modified) accordingly. Validation functions such as $keyvalidation, $occvalidation, and $instancevalidation are also set to 1 (requires validation) accordingly. 

## Example: Moving Field Values to Another Occurrence 

The following example moves the current values of the fields in the variable $FIELDS$ in entity, ENT, to the occurrence stated in $result. 

    ; find occurrence with same key
    ; update occurrence
    
    operation uupdate ENT
    params
       occurrence ENT :IN
    endparams
    
    findkey ENT
    moveocc ENT, $result, $fields$
    
    end ; end occurrence

**Related Information**  

[$fieldmod](fieldmod.md "Return the modification status of a field.")

[$occmod](occmod.md "Return the modification status of an occurrence.")

[$occdbmod](occdbmod.md "Return the modification status of a database occurrence.")

[$instancemod](instancemod.md "Return the modification status of data in the current component instance.")

[$instancedbmod](instancedbmod.md "Return the modification status of database fields in the current component instance.")

[$keyvalidation](keyvalidation.md "Identify whether a key requires validation.")

[$occvalidation](occvalidation.md "Identify whether an occurrence requires validation.")

[$instancevalidation](instancevalidation.md "Identify whether data in the component instance requires validation.")