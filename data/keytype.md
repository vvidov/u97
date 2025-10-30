[📋 Table of Contents](../toc.md)

---

# $keytype

Return the type of the specified key. 

$keytype (Entity, KeyNumber)

## Parameters

  * Entityentity name; can be a literal name, string, variable, function, parameter, or indirect reference to a field. 

  * KeyNumberkey that is to be located; can be a constant, or a field (or indirect reference to a field), a variable, or a function that can be converted to a whole (integer) number; the value will be truncated to form an integer. 

    * 1, the primary key. 

    * 2, 3, 4, and so on, the number that identifies a candidate key that has been defined for Entity on the Define Key form. 

## Return Values

Table 1. Values returned in $status  Value  |  Meaning   
---|---  
""  | An error occurred. $procerror contains the exact error.   
"P"  | _KeyNumber_ indicates a primary key (that is, _KeyNumber_ is 1).   
"C" |  _KeyNumber_ indicates a candidate key.   
"I" | _KeyNumber_ indicates an index.   
  
Table 2. Values of $procerror Commonly Returned Following $keytypeValue  |  Error constant  |  Meaning   
---|---|---  
-1102  |  <UPROCERR_ENTITY> |  The entity name provided is not a valid name or the entity is not painted on the component.   
-1104  |  <UPROCERR_KEY> |  The key number provided is not valid; for example, the key number was out of range.   
  
## Use

Allowed in all Uniface component types.

## Example: Defining the Validation for Specific Keys 

The following example uses the $keytype function to define the validation for specific keys in the Validate Key trigger. (The Validate Key trigger is activated only for primary and candidate keys.) 

    ; trigger: Validate Key
    ; perform validation for the primary key
    ; perform validation for all candidate keys
    ; oops
    
    selectcase $keytype("MYENTITY", $curkey)
       case "P"
          ...
       case "C"
          ...
       elsecase
          message "Cannot validate this key"
          message "Context: %%$dataerrorcontext"
    endselectcase

**Related Information**  

validate

validatefield

validatekey

validateocc

[$dataerrorcontext](dataerrorcontext.md "Return the context of the last validation error.")

[$keymod](keymod.md "Return an indication if the specified key has been modified.")

$keyvalidation

$totkeys