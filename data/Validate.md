[📋 Table of Contents](../toc.md)

---

# validate

Validate all data marked as modified. 

validate

validate/e {Entity} 

validate/o {Entity} 

## Switches

  * /evalidate only the modified occurrences of Entity and its inner entities. 

  * /ovalidate only the current occurrence of Entity and its inner entities. 

## Parameters

Entityentity whose data is to be validated. Can be a string, or a field, variable, function, or parameter that evaluates to a string containing the entity name. If omitted, the current entity ($entname) is used. 

## Return Values

The values returned in $status following validate are: 

Table 1. Values returned in $statusValue | Meaning  
---|---  
<0 | An error occurred. $procerror contains the exact error.   
>=0 | Statement executed successfully  
  
Table 2. Values Commonly Returned by $procerror Following validate Value  |  Error constant  |  Meaning   
---|---|---  
-34  |  <UGENERR_CURRENCY> |  Changes to the active path not allowed.   
-35  |  <UGENERR_4GL_SAYS_ERROR> |  A trigger returned a negative value in $status.   
-300  |  <UVALERR_SYNTAX> |  An error in declarative syntax occurred.   
-303  |  <UVALERR_KEY_EMPTY> |  A key field is empty.   
-1102  |  <UPROCERR_ENTITY> |  The entity name provided is not a valid name or the entity is not painted on the component.   
  
Whenever one or more errors occur, the function $dataerrorcontext contains information about the exact context of the error first validation error encountered by validate; the function $procerrorcontext indicates the exact location of this error. 

## Use

Allowed in Uniface Server Page, form, session service, entity service, service components (and in report components that are not self-contained). 

## Description

The validate statement builds a list of data within the component that is marked as modified and has not previously been successfully validated. It then activates the necessary Validate Field, Validate Key, and Validate Occurrence triggers for each modification. For example, if a modified non-key field needs to be validated, only the Validate Field and Validate Occurrence triggers are activated. 

As each stage of the validation process completes successfully, the corresponding validation flag ($fieldvalidation, $keyvalidation, $occvalidation) is set to 0. When the entire process completes successfully, $instancevalidation is set to 0. 

![Note icon](../images/note_icon.gif)Note: Validation statements (validatefield, validatekey, validateocc, and validate) activate the Validate triggers (Validate Field, Validate Key, and Validate Occurrence triggers). You should therefore be careful when using these statements in Validate triggers. 

Used without a switch, the validate statement validates all modified data within the component. The scope of the modified data to be validated can be restricted by supplying one of the switches. 

## Sequence of validation

During the validation process, the data in the component is searched in a depth-first fashion, traversing the occurrences in the component structure from top to bottom, left to right, validating occurrences of the inner entities before validating the outer occurrence. For each occurrence that needs validating, the following actions occur: 

  1. For the primary key: 

     * Declarative checks and Validate Field trigger, for each field of the primary key that needs validation 

     * Validate Key trigger, for the primary key, if the primary key needs validation 

  2. For each candidate key: 

     * Declarative checks and Validate Field trigger, for each field of the candidate key that needs validation 

     * Validate Key trigger, for the candidate key, if the Validate property for the candidate key is clicked _on_ (on the Define Key form) and the candidate key needs validation 

  3. For each remaining field that has been modified: 

     * Declarative checks 

     * Validate Field trigger, if the field needs validation 

  4. For the occurrence: 

     * Declarative checks 

     * Validate Occurrence trigger, if the occurrence needs validation 

The extent of the activation of triggers depends on the particular validation Proc statements used. This is summarized in the following table: 

Table 3. Activation of triggers during validation Statement  |  Validate Field trigger activated ...  |  Validate Key trigger activated ...  |  Validate Occurrence trigger activated ...   
---|---|---|---  
validate _For all occurrences in the component:_ |  All fields that need validation  |  All keys that need validation  |  All occurrences that need validation   
validate/e _For all occurrences of the specified entity and all its inner entities:_ |  All fields that need validation  |  All keys that need validation  |  All occurrences that need validation   
validate/o _For the specified occurrence and all its inner entities:_ |  All fields that need validation  |  All keys that need validation  |  All occurrences that need validation   
validateocc _For the specified occurrence (no inner entities):_ |  All fields that need validation  |  All keys that need validation  |  That occurrence only   
validatekey _For the specified key:_ |  All key fields that need validation  |  That key only  |   
validatefield _For the specified field:_ |  That field only  |  |   
  
## Example: validate

The following example validates all modified (and nonvalidated) occurrences of the entity CUSTOMER, along with modified occurrences of any inner entities: 

     $MYENTITY$ = "CUSTOMER"
    validate/e "%%$MYENTITY$"

**Proc**  

[validatefield](validatefield.md "Validate a field of the current occurrence.")

[validatekey](validatekey.md "Validate a key of the current occurrence.")

[validateocc](validateocc.md "Validate an occurrence.")

[$dataerrorcontext](dataerrorcontext.md "Return the context of the last validation error.")

[$procerrorcontext](procerrorcontext.md "Return the location of the error specified by $procerror.")

[$fieldvalidation](fieldvalidation.md "Identify whether a field requires validation.")

[$instancevalidation](instancevalidation.md "Identify whether data in the component instance requires validation.")

[$keyvalidation](keyvalidation.md "Identify whether a key requires validation.")

[$occvalidation](occvalidation.md "Identify whether an occurrence requires validation.")

**Triggers**  

[Validate Field](ValidateField.md "Location for handling procedural field validation.")

[Validate Field](ValidateField.md "Location for handling procedural field validation.")

[Validate Occurrence](ValidateOccurrence.md "Location for handling procedural occurrence validation.")