[📋 Table of Contents](../toc.md)

---

# validateocc

Validate an occurrence. 

validateocc {Entity} 

## Parameters

Entityentity whose data is to be validated. Can be a string, or a field, variable, function, or parameter that evaluates to a string containing the entity name. If omitted, the current entity ($entname) is used. 

## Return Values

Table 1. Values returned in $statusValue | Meaning  
---|---  
<0 | An error occurred. $procerror contains the exact error.   
>=0 | Statement executed successfully  
  
Table 2. Values commonly returned by $procerror following validateocc Value  |  Error constant  |  Meaning   
---|---|---  
-34  |  <UGENERR_CURRENCY> |  Changes to the active path not allowed.   
-35  |  <UGENERR_4GL_SAYS_ERROR> |  A trigger returned a negative value in $status.   
-300  |  <UVALERR_SYNTAX> |  An error in declarative syntax occurred.   
-302  |  <UVALERR_KEY_PROFILE> |  A key field contains a profile character or the key is incomplete.   
-303  |  <UVALERR_KEY_EMPTY> |  A key field is empty.   
-1102  |  <UPROCERR_ENTITY> |  The entity name provided is not a valid name or the entity is not painted on the component.   
  
Whenever an error occurs, the entity-level On Error is activated. The function $dataerrorcontext contains information about the exact context of the error, and the function $procerrorcontext indicates the exact location of the error. 

## Use

Allowed in Uniface Server Page, form, session service, entity service, and service components (and in report components that are not self-contained). 

## Description

The validateocc statement validates the current occurrence of Entity. If any field of the occurrence is marked as modified and has not been successfully validated, the necessary Validate Field, Validate Key, and Validate Occurrence triggers are activated. (For more information on the sequence and extent of declarative checks and trigger activation, see validate. ) 

validateocc validates only the current occurrence; it does not validate related inner entities. In contrast, the validate/o statement validates all inner entities in addition to the current occurrence. 

You can use the function $occvalidation to determine if an occurrence requires validation. 

As each stage of the validation process completes successfully, the corresponding validation flag ($fieldvalidation and $keyvalidation) is set to 0. When the entire process completes successfully, $occvalidation is set to 0\. 

![Note icon](../images/note_icon.gif)Note: Validation statements (validatefield, validatekey, validateocc, and validate) activate the Validate triggers (Validate Field, Validate Key, and Validate Occurrence triggers). You should therefore be careful when using these statements in Validate triggers. 

    $MYOCC$ = "CUSTID.CUSTOMER"
    validateocc $MYOCC$

**Proc**  

validate

[validatefield](validatefield.md "Validate a field of the current occurrence.")

[validatekey](validatekey.md "Validate a key of the current occurrence.")

[$entname](entname.md "Return the name of the current entity or check for the existence of an entity in the component.")

[$dataerrorcontext](dataerrorcontext.md "Return the context of the last validation error.")

[$procerrorcontext](procerrorcontext.md "Return the location of the error specified by $procerror.")

[$occvalidation](occvalidation.md "Identify whether an occurrence requires validation.")

[$fieldvalidation](fieldvalidation.md "Identify whether a field requires validation.")

[$keyvalidation](keyvalidation.md "Identify whether a key requires validation.")

**Triggers**  

[Validate Field](ValidateField.md "Location for handling procedural field validation.")

[Validate Key](ValidateKey.md "Location for handling procedural key validation.")

[Validate Occurrence](ValidateOccurrence.md "Location for handling procedural occurrence validation.")