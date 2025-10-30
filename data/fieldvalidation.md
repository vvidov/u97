[📋 Table of Contents](../toc.md)

---

# $fieldvalidation

Identify whether a field requires validation. 

$fieldvalidation{(Field)} 

## Parameters

If the Fieldfield name; optional; can be a literal field name, a string, or a variable, function, parameter, or indirect reference to a field containing the name. It can optionally contain a qualified field name, for example MYFLD.MYENT. If omitted, the current field is used. 

## Return Values

Value  |  Meaning   
---|---  
""  |  An error occurred. $procerror contains the exact error.   
0  |  Field does not require validation because it has not been modified or it has already been successfully validated.  Check the value of $fieldmod to determine which of these situations applies.   
1  |  Field requires validation.   
  
Table 1. Values of $procerror Commonly Returned Following $fieldvalidation Value  |  Error constant  |  Meaning   
---|---|---  
-1101  |  <UPROCERR_FIELD> |  An incorrect field name was provided; either the field name is not valid syntactically or the field is not available in the component.   
  
## Use

Allowed in form and service components (and in report components that are not self-contained). 

## Description

All fields of an entity can be validated. Data in a field needs validation in the following circumstances: 

  * Data in the field has been modified ($fieldmod is 1), but has not yet been successfully validated ($fieldvalidation is also 1). 

  * Validation has been demanded by Proc code ($fieldcheck is 1), regardless of the value of $fieldvalidation. 

     $MYFIELD$ = "CUSTID.CUST"
    if ( $fieldvalidation($MYFIELD$))
    ...
    endif

**Related Information**  

validate

validatefield

[$fieldcheck](fieldcheck.md "Return or set the requirement for field checking.")

[$fieldmod](fieldmod.md "Return the modification status of a field.")

[$fielddbmod](fielddbmod.md "Return the modification status of a database field.")

$instancevalidation

$keyvalidation

$occvalidation