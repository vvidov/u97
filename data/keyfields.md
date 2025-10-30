[📋 Table of Contents](../toc.md)

---

# $keyfields

Return a list of the fields that make up a key or index. 

$keyfields(Entity, KeyNumber)

## Parameters

  * Entityentity name; can be a literal name, string, variable, function, parameter, or indirect reference to a field.

  * KeyNumberkey that is to be located; can be a constant, or a field (or indirect reference to a field), a variable, or a function that can be converted to a whole (integer) number; the value will be truncated to form an integer. 

    * 1, the primary key. 

    * 2, 3, 4, and so on, the number that identifies a candidate key that has been defined for Entity on the Define Key form. 

## Return Values

  * String that contains an indexed list of the fields that make up the specified key or index. 

  * An empty string ("") is returned if the referenced entity is a non-database entity, or if an error occurred. $procerror contains a negative value that identifies the exact error. 

Table 1. Values of $procerror Commonly Returned Following $keyfieldsValue  |  Error constant  |  Meaning   
---|---|---  
-1102  |  <UPROCERR_ENTITY> |  The entity name provided is not a valid name or the entity is not painted on the component.   
-1104  |  <UPROCERR_KEY> |  The key number provided is not valid; for example, the key number was out of range.   
  
## Use

Allowed in form and service components (and in report components that are not self-contained). 

The following example use the $keyfields statement:

    $MAXKEYS$ = $totkeys
    $KEYNBR$ = 1
    while ($KEYNBR$ <= $MAXKEYS$)
       putmess "Keyfields = %%$keyfields($entname, $KEYNBR$)%%%"
       $KEYNBR$ = $KEYNBR$ + 1
    endwhile

**Related Information**  

validate

validatefield

validatekey