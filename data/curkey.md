[📋 Table of Contents](../toc.md)

---

# $curkey

Return the number of the current key in a Validate Key or Leave Modified Key trigger. 

$curkey

## Return Values

Table 1. Values Returned by $curkey Value  |  Meaning   
---|---  
>1  |  Key number of a candidate key as defined on the Define Key form   
1  |  Primary key   
""  |  An error occurred   
  
Table 2. Values returned by $procerror following $curkey Value  |  Error constant  |  Meaning   
---|---|---  
-1304  |  <UPROCERR_UNKNOWN_CONTEXT> |  Function not allowed, unknown context. For example, $curkey was encountered in an incorrect trigger.   
  
## Use

Allowed in form, session service, entity service, and service components (and in report components that are not self-contained), only in a Validate Key or Leave Modified Key trigger. 

## Description

The $curkey function returns the key number in the current occurrence for which the Validate Key or Leave Modified Key trigger was activated. 

## Example: Validating Keys and Error Handling 

The following example uses the $curkey function to perform specific validation for each key: 

    ; trigger: Validate Key
    
    selectcase $curkey
       case 1 ;perform validation for the primary key
       ...
       case 2 ;perform validation for candidate key #2
    ...
       case 4 ;perform validation for candidate key #4
    ...
       elsecase
          message "Error %%$procerror occurred at %%$procerrorcontext"
          message "Context: %%$dataerrorcontext"
    endselectcase

**Related Information**  

validate

validatekey

validateocc

$keytype

$keyvalidation

$totkeys

$dataerrorcontext

Leave Modified Key

Validate Key