[📋 Table of Contents](../toc.md)

---

# $occvalidation

Identify whether an occurrence requires validation. 

$occvalidation{(Entity)} 

## Parameters

  * _Entity_ entity name; can be a literal name, string, variable, function, parameter, or indirect reference to a field. If omitted, the current entity is used. 

## Return Values

Table 1. Values returned in $status  Value  |  Meaning   
---|---  
""  | Entity is not valid, for example, the field name is not drawn.   
0  |  Occurrence does not require validation, either becasue the occurrence has not been modified or it has already been successfully modified. Check the the value of $occmod to determine which of these situations applies.   
1  | Occurrence requires validation.   
  
## Use

Allowed in form and service components (and in report components that are not self-contained). 

## Description

$occvalidation enables you to check whether an occurrence requires validation. An occurrence needs validation in either of the following circumstances: 

  * Data in one of the fields of the occurrence has been modified ($occmod is 1), but has not yet been successfully validated ($occvalidation is also 1). 

  * Validation has been demanded by Proc code ($occcheck is 1), regardless of the value of $occvalidation. 

In this example $occvalidation returns the validation status of the current occurrence of an entity. 

    ; Field Gets Focus trigger of DUMMY
    ; DUMMY and FLD2 are non-database fields
    ; enter an appropriate entity name in FLD2
    
    $8 = $occvalidation("%%FLD2%%%")
    selectcase($8)
       case ""
          message/error "Entity name is not valid"
       case 0
          message/info "The occurrence is valid"
       case 1
          message/info "The occurrence requires validation"
    endselectcase

**Related Information**  

validate

validateocc

[$fieldvalidation](fieldvalidation.md "Identify whether a field requires validation.")

[$instancevalidation](instancevalidation.md "Identify whether data in the component instance requires validation.")

[$keyvalidation](keyvalidation.md "Identify whether a key requires validation.")

[$occcheck](occcheck.md "Return or set the requirement for checking an occurrence.")

[$occmod](occmod.md "Return the modification status of an occurrence.")