[📋 Table of Contents](../toc.md)

---

# $ocxhandle

Return the handle of the requested OCX object.

$ocxhandle(Field)

## Parameters

Fieldfield name; can be a literal name, a string, or a field (or indirect reference to a field), a variable, or a function that evaluates to a string. Mandatory.

## Return Values

  * Handle of the OCX object encapsulated in the OCX container widget. 

  * A NULL handle is returned if Field is not an OCX object or if an error occurs during the evaluation of this function. $procerror contains a negative value that identifies the exact error. 

Table 1. Values of $procerror Commonly Returned Following $occhandle Value |  Error constant  |  Meaning   
---|---|---  
-1101  |  UPROCERR_FIELD  |  An incorrect field name was provided; either the field name is not valid syntactically or the field is not available in the component.   
-1102  |  UPROCERR_ENTITY  |  The entity name provided is not a valid name or the entity is not painted on the component.   
  
## Use

Allowed in form components.