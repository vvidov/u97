[📋 Table of Contents](../toc.md)

---

# $keymod

Return an indication if the specified key has been modified. 

$keymod(Entity, KeyNumber)

## Parameters

  * Entityentity name; can be a literal name, string, variable, function, parameter, or indirect reference to a field. 

  * KeyNumberkey that is to be located; can be a constant, or a field (or indirect reference to a field), a variable, or a function that can be converted to a whole (integer) number; the value will be truncated to form an integer. 

    * 1, the primary key. 

    * 2, 3, 4, and so on, the number that identifies a candidate key that has been defined for Entity on the Define Key form. (Indexes are not allowed.) 

## Return Values

Table 1. Values returned in $keymod Value  |  Meaning   
---|---  
0  | Specified key has not been modified.   
>0  | Specified key has been modified.   
"" | An error occurred. $procerror contains the exact error.   
  
Table 2. Values of $procerror Commonly Returned Following $keymodValue  |  Error constant  |  Meaning   
---|---|---  
-1102  |  <UPROCERR_ENTITY> |  The entity name provided is not a valid name or the entity is not painted on the component.   
-1104  |  <UPROCERR_KEY> |  The key number provided is not valid; for example, the key number was out of range.   
-1128  |  <UPROCERR_NOT_A_KEY> |  The key number specified is an index.   
  
## Use

Allowed in form and service components (and in report components that are not self-contained). 

The following example uses the $keymod function: 

    if ( $keymod("CUST", 2) & !$keyvalidation("CUST", 2) )
       message "The modification of the second key of CUST has been validated."
    endif

**Related Information**  

validate

validatefield

validatekey

validateocc

$keytype

$keyvalidation

$totkeys