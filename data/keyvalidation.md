[📋 Table of Contents](../toc.md)

---

# $keyvalidation

Identify whether a key requires validation. 

$keyvalidation(Entity, KeyNumber)

## Parameters

  * Entityentity name; can be a literal name, string, variable, function, parameter, or indirect reference to a field.

  * KeyNumberkey that is to be located; can be a constant, or a field (or indirect reference to a field), a variable, or a function that can be converted to a whole (integer) number; the value will be truncated to form an integer. 

    * 1, the primary key. 

    * 2, 3, 4, and so on, the number that identifies a candidate key that has been defined for Entity. (Indexes are not allowed.) 

## Return Values

Table 1. Values returned in $keyvalidation Value  |  Meaning   
---|---  
"" | An error occurred. $procerror contains the exact error.   
0  | No validation is required.   
1  | Key requires validation.   
  
Table 2. Values of $procerror Commonly Returned Following $keyvalidationValue  |  Error constant  |  Meaning   
---|---|---  
-1102  |  <UPROCERR_ENTITY> |  The entity name provided is not a valid name or the entity is not painted on the component.   
-1104  |  <UPROCERR_KEY> |  The key number provided is not valid; for example, the key number was out of range.   
-1128  |  <UPROCERR_NOT_A_KEY> |  The key number specified is an index.   
  
## Use

Allowed in form and service components (and in report components that are not self-contained). 

## Description

A key needs validation in either of the following circumstances: 

  * Validation is required because data in one of the fields that makes up the key has been modified ($keymod is 1), but has not yet been successfully validated ($keyvalidation is also 1). 

  * Validation has been demanded by Proc code ($keycheck is 1), regardless of the value of $keyvalidation. 

## Example: Validating Keys 

The following example uses the $keyvalidation function: 

    ; for each key
    ; if validation is pending,
    ; do it
    ; uh-oh
    ; next key, please
    
    $MYENT$ = "CUST"
    $1 = 1
    while ( $1 <= $totkeys($MYENT$))
       if ($keyvalidation ($MYENT$, $1) > 0)
          validatekey $MYENT$, $1
          if ($status < 0)
             return -1
          endif
       endif
       $1 = $1 + 1
    endwhile

**Related Information**  

validate

validatefield

validatekey

validateocc

$occvalidation