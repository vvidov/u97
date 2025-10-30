[📋 Table of Contents](../toc.md)

---

# $keycheck

Return or set the requirement for checking a key. 

$keycheck(Entity, KeyNumber)

$keycheck(Entity, KeyNumber) = Expression

set | reset $keycheck(Entity, KeyNumber)

## Parameters

  * Entityentity name; can be a literal name, string, variable, function, parameter, or indirect reference to a field. 

  * KeyNumberkey that is to be located; can be a constant, or a field (or indirect reference to a field), a variable, or a function that can be converted to a whole (integer) number; the value will be truncated to form an integer. 

    * 1, the primary key. 

    * 2, 3, 4, and so on, the number that identifies a candidate key that has been defined for Entity on the Define Key form. (Indexes are not allowed.) 

## Return Values

Table 1. Values returned in $keycheck Value  |  Meaning   
---|---  
0  | Key checking is _not_ enabled.   
1  |  Key checking is currently enabled.   
  
If an error occurs, $procerror$procerror contains a negative value that identifies the exact error. 

Table 2. Values of $procerror Commonly Returned Following $keycheckValue  |  Error constant  |  Meaning   
---|---|---  
-1102  |  <UPROCERR_ENTITY> |  The entity name provided is not a valid name or the entity is not painted on the component.   
-1104  |  <UPROCERR_KEY> |  The key number provided is not valid; for example, the key number was out of range.   
-1128  |  <UPROCERR_NOT_A_KEY> |  The key number specified is an index.   
  
Table 3. Values returned in $status when $keycheck is used as the target of an assignment:  Value  |  Meaning   
---|---  
"" | Kkey checking could not be enabled because an error occurred.   
1  | key checking was successfully enabled.   
  
## Use

Allowed in form and service components (and in report components that are not self-contained). 

## Description

The function $keycheck returns a value that indicates whether the developer intends for validation to be carried out for the specified key the next time that it can occur. If $keycheck indicates that validation is demanded, the validation is performed regardless of whether validation is actually required. (Validation is required when both $keymod and $keyvalidation are 1, indicating that the key has been modified, but has not yet been validated.) 

Validation can occur when the user leaves all fields of the key (for example, with ^NEXT_FIELD, ^PREV_FIELD, or a mouse click); when an explicit validation statement is encountered (for example, validatekey); or when a store statement is encountered. It includes syntax checks on the fields comprising the key, activation of the Validate Key trigger, and, in forms only, activation of the Leave Modified Key trigger. After validation completes, $keycheck is set to 0. 

You can also use $keycheck as the target in the left-hand side of an assignment. Set $keycheck to 1 to require checking for the specified key; set it to 0 to let Uniface take responsibility for validation. For example: 

    $keycheck = !$keycheck

Because $keycheck is essentially a Boolean function, when Expression evaluates to a nonzero value, $keycheck becomes 1. 

## Example: Checking for Keys 

The following example shows this function being used in the Occurrence Gets Focus trigger: 

    ; trigger: Occurrence Gets Focus:
    ; check of primary key needed
    ; check of candidate key needed
    
    set $keycheck(CUST_NUMBER.CUSTOMER, 1)
    set $keycheck(CUST_NUMBER.CUSTOMER, 2)

**Related Information**  

validate

validatefield

validatekey

validateocc

[$fieldcheck](fieldcheck.md "Return or set the requirement for field checking.")

[$fieldendmod](fieldendmod.md "Return the modification status of a field when the field is exited.")

[$fieldmod](fieldmod.md "Return the modification status of a field.")

[$fieldvalidation](fieldvalidation.md "Identify whether a field requires validation.")

$occcheck

$occmod

$occvalidation

Leave Modified Key

Validate Key