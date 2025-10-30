[📋 Table of Contents](../toc.md)

---

# $totkeys

Return the total number of keys for an entity. 

$totkeys{(Entity)} 

## Parameters

Entityentity name; can be a literal name, string, variable, function, parameter, or indirect reference to a field. If omitted, the current entity is used. 

## Return Values

Table 1. Values returned in $totkeys Value  |  Meaning   
---|---  
""  | An error occurred. $procerror contains the exact error.   
>=1  | Total number of primary keys, candidate keys, and indexes.   
  
Table 2. Values of $procerror Commonly Returned Following $totkeysValue  | Error constant | Meaning  
---|---|---  
-1102 | <UPROCERR_ENTITY> | The entity name provided is not a valid name or the entity is not painted on the component.   
  
## Use

Allowed in all Uniface component types.

## Example: Validating Keys in Batch Mode 

The following example uses the $totkeys function to validate primary and candidate keys in batch mode: 

    $KEYNBR$ = 1
    $MAXKEYS$ = $totkeys
    while ($KEYNBR$ < $MAXKEYS$)
       if ($keytype($entname, $KEYNBR$) = "P" | $keytype($entname, $KEYNBR$) = "C")
          validatekey $entname, $KEYNBR$
       endif
       $KEYNBR$ = $KEYNBR + 1
    endwhile

**Related Information**  

validate

validatefield

validatekey

validateocc

[$dataerrorcontext](dataerrorcontext.md "Return the context of the last validation error.")

[$keyfields](keyfields.md "Return a list of the fields that make up a key or index.")

[$keymod](keymod.md "Return an indication if the specified key has been modified.")

[$keytype](keytype.md "Return the type of the specified key.")

[$keyvalidation](keyvalidation.md "Identify whether a key requires validation.")