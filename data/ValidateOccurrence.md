[📋 Table of Contents](../toc.md)

---

# Validate Occurrence

Location for handling procedural occurrence validation.

Characteristic | Description  
---|---  
Trigger abbreviation| VLDO  
Default Proc| udefault.xml  
Default action|  If no Proc code is present in this trigger, there is no action; both $status, $occvalidation, and $occcheck are set to 0.   
Return values|  If $status is less than zero, validation is considered to have failed and the entity-level On Error trigger is activated.   
  
## Trigger Activation

The Validate Occurrence trigger is activated for occurrences that need validation, in the following cases: 

  * During the processing of a store statement. 

  * After declarative checks and, in forms, before the Leave Modified Occurrence trigger is activated. 

  * As a result of executing one of the validation statements (validate or validateocc). 

An occurrence needs validation if one of the following conditions is met: 

  * The occurrence requires validation because at least one of its fields has been modified ($occmod is 1) but the occurrence has not yet been successfully validated ($occvalidation is 1). 

  * Validation has been demanded by Proc code ($occcheck is 1). 

## Description

The Validate Occurrence trigger defines the procedural checks that are done to validate a modified occurrence. The trigger is activated during either implicit or explicit validation, that is, when one of the following conditions occur: 

  * Explicitly, during the processing of one of the validation statements (validate or validateocc). 

  * Implicitly, during the processing of a store statement. 

  * Implicitly, prior to the Leave Modified Occurrence trigger. 

Validation is performed only if the occurrence is marked as modified ($occmod is 1) and still requires validation ($occvalidation is 1) or if $occcheck is 1. 

Because the validation statements (validatefield, validatekey, validateocc, and validate) activate the Validate triggers (Validate Field, Validate Key, and Validate Occurrence triggers), these statements should be used with caution within the Validate triggers. 

In the following example, the fields CITY and ZIP_CODE are cross-checked with each other before the occurrence is considered valid: 

    ;Trigger: Validate Occurrence
    if ( CITY = "" & ZIP_CODE = "") ;city & zip are missing
       $status = -1 ;oops!
    elseif ( CITY = "" & ZIP_CODE !="") ;city is blank, but zip is present
       activate "LOCATOR".FILL_CITY_FROM_ZIP(CITY, ZIP_CODE)
    elseif ( CITY != "" & ZIP_CODE = "") ;city is present, but zip isn't
       $status = -2 ;can't help here
    else ;both city and zip are present
       activate "LOCATOR".MATCH_CITY_ZIP(CITY, ZIP_CODE)
    endif
    
    return ($status) ;return what we've got

**Proc**  

[$fieldvalidation](fieldvalidation.md "Identify whether a field requires validation.")

[$instancevalidation](instancevalidation.md "Identify whether data in the component instance requires validation.")

[$keyvalidation](keyvalidation.md "Identify whether a key requires validation.")

[$occdbmod](occdbmod.md "Return the modification status of a database occurrence.")

[$occcheck](occcheck.md "Return or set the requirement for checking an occurrence.")

[$occmod](occmod.md "Return the modification status of an occurrence.")

[$occvalidation](occvalidation.md "Identify whether an occurrence requires validation.")

[validatefield](validatefield.md "Validate a field of the current occurrence.")

[validatekey](validatekey.md "Validate a key of the current occurrence.")

validateocc

**Triggers**  

**Related Information**  

[Leave Modified Occurrence](LeaveModifiedOccurrence.md "Entity \(only in form components, not in the Web environment\)")

[Store](Store.md "Location for handling the processing that should occur after the structure editor function ^STORE is activated.")

[Validate Field](ValidateField.md "Location for handling procedural field validation.")

[Validate Key](ValidateKey.md "Location for handling procedural key validation.")