[📋 Table of Contents](../toc.md)

---

# validatekey

Validate a key of the current occurrence. 

validatekey Entity{, KeyNumber} 

## Parameters

  * Entityentity in which a key is to be validated. Can be a string, or a field, variable, function, or parameter that evaluates to a string containing the entity name. 

  * KeyNumberkey that is to be located (as defined for Entity on the Define Key form); can be constant, or a field (or indirect reference to a field), a variable, or a function that can be converted to a whole (integer) number; the value will be truncated to form an integer. 

If omitted, the default value of 1 (the primary key) is chosen. Higher KeyNumbers (2, 3, 4, and so on) identify a candidate key depending upon your model definition. Indexes are not allowed. 

## Return Values

Table 1. Values returned in $statusValue | Meaning  
---|---  
<0 | An error occurred. $procerror contains the exact error.   
>=0 | Statement executed successfully  
  
Table 2. Values commonly returned by $procerror following validatekey Value  |  Error constant  |  Meaning   
---|---|---  
-34  |  <UGENERR_CURRENCY> |  Changes to the active path not allowed.   
-35  |  <UGENERR_4GL_SAYS_ERROR> |  A trigger returned a negative value in $status.   
-300  |  <UVALERR_SYNTAX> |  An error in declarative syntax occurred.   
-302  |  <UVALERR_KEY_PROFILE> |  A key field contains a profile character or the key is incomplete.   
-303  |  <UVALERR_KEY_EMPTY> |  A key field is empty.   
-1102  |  <UPROCERR_ENTITY> |  The entity name provided is not a valid name or the entity is not painted on the component.   
-1104  |  <UPROCERR_KEY> |  The key number provided is not valid; for example, the key number was out of range.   
  
Whenever an error occurs, the entity-level On Error is activated. The function $dataerrorcontext contains information about the exact context of the error, and the function $procerrorcontext indicates the exact location of the error. 

## Use

Allowed in Uniface Server Page, form, session service, entity service, and service components (and in report components that are not self-contained). 

## Description

The validatekey statement validates the specified key of the current occurrence of Entity. If any field of the key is marked as modified and has not been successfully validated, the necessary Validate Field triggers and the Validate Key trigger are activated. (For more information on the sequence and extent of declarative checks and trigger activation, see validate.) 

As each field of the key is successfully validated, the corresponding validation flag ($fieldvalidation) is set to 0. When the entire key is successfully validated, $keyvalidation is set to 0. 

![Note icon](../images/note_icon.gif)Note: Validation statements (validatefield, validatekey, validateocc, and validate) activate the Validate triggers (Validate Field, Validate Key, and Validate Occurrence triggers). You should therefore be careful when using these statements in Validate triggers. 

The following operation validates a new primary key that it receives as an argument: 

    operation NEWKEYCHECK
    params
       string NEWKEY : IN
       boolean OK : OUT
    endparams
    
    PK1.MYENT = NEWKEY
    validatekey "MYENT", 1
    if ($status = 0)
      OK = <TRUE>
    else
      OK = <FALSE>
    endif

**Proc**  

validate

[validatefield](validatefield.md "Validate a field of the current occurrence.")

validateocc

[$dataerrorcontext](dataerrorcontext.md "Return the context of the last validation error.")

[$procerrorcontext](procerrorcontext.md "Return the location of the error specified by $procerror.")

[$keyvalidation](keyvalidation.md "Identify whether a key requires validation.")

[$fieldvalidation](fieldvalidation.md "Identify whether a field requires validation.")

**Triggers**  

[Validate Field](ValidateField.md "Location for handling procedural field validation.")

[Validate Key](ValidateKey.md "Location for handling procedural key validation.")

Validate Occurrence