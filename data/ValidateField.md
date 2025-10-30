[📋 Table of Contents](../toc.md)

---

# validatefield

Validate a field of the current occurrence. 

validatefield Field

## Parameters

Fieldfield to validate; can be a literal name, an indirect reference to a field, a string, or a variable, function, or parameter that evaluates to a string.

## Return Values

Table 1. Values returned in $statusValue | Meaning  
---|---  
<0 | An error occurred. $procerror contains the exact error.   
>=0 | Statement executed successfully  
  
Table 2. Values Commonly Returned by $procerror Following validatefield Value  |  Error constant  |  Meaning   
---|---|---  
-34  |  <UGENERR_CURRENCY> |  Changes to the active path not allowed.   
-35  |  <UGENERR_4GL_SAYS_ERROR> |  A trigger returned a negative value in $status.   
-300  |  <UVALERR_SYNTAX> |  An error in declarative syntax occurred.   
-1101  |  <UPROCERR_FIELD> |  An incorrect field name was provided; either the field name is not valid syntactically or the field is not available in the component.   
  
Whenever an error occurs, the field-level On Error is activated. The function $dataerrorcontext contains information about the exact context of the error, and the function $procerrorcontext indicates the exact location of the error. 

## Use

Allowed in Uniface Server Page, form, session service, entity service, (and in report components that are not self-contained). 

## Description

The validatefield statement validates the specified field of the current occurrence. If the field is marked as modified and has not been successfully validated or if $fieldcheck is 1, declarative checks for Field are performed and the Validate Field trigger is activated. (The section titled Sequence of validation in the discussion of the validate statement describes the sequence and extent of declarative checks and trigger activation.) 

If the field is successfully validated, the Validate Field trigger sets $fieldvalidation to 0. 

![Note icon](../images/note_icon.gif)Note: Validation statements (validatefield, validatekey, validateocc, and validate) activate the Validate triggers (Validate Field, Validate Key, and Validate Occurrence triggers). You should therefore be careful when using these statements in Validate triggers. 

    $MYFIELD$ = "CUSTID.CUSTOMER"
    validatefield $MYFIELD$

**Proc**  

validate

validatekey

validateocc

[$fieldcheck](fieldcheck.md "Return or set the requirement for field checking.")

[$fieldvalidation](fieldvalidation.md "Identify whether a field requires validation.")

[$dataerrorcontext](dataerrorcontext.md "Return the context of the last validation error.")

[$procerrorcontext](procerrorcontext.md "Return the location of the error specified by $procerror.")

**Triggers**  

[Validate Field](ValidateField.md "Location for handling procedural field validation.")

Validate Key

Validate Occurrence