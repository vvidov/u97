[📋 Table of Contents](../toc.md)

---

# $dataerrorcontext

Return the context of the last validation error. 

$dataerrorcontext

## Return Values

Associative list that describes the context in which the error occurred.

Table 1. Associative list items returned by $dataerrorcontext Item  |  Meaning   
---|---  
CONTEXT=VALIDATION |  The error occurred during validation.   
TOPIC=FIELD |  Error occurred during a procedural check in a Validate Field trigger.   
TOPIC=KEY |  Error occurred during a procedural check in a Validate Key trigger.   
TOPIC=OCC |  Error occurred during a procedural check in a Validate Occurrence trigger.   
TOPIC=SYNTAX |  Error occurred during a declarative check.   
OCC=_OccurrenceNumber_ |  Occurrence number where error occurred.   
KEY=_KeyNumber_ |  When TOPIC=KEY, the key number that caused the error.  Otherwise, omitted.   
OBJECT=_Field_._Entity_._Model_ |  When TOPIC=FIELD, the field, entity, and model at which the error occurred, in uppercase characters.  When TOPIC=SYNTAX and the error occurred at field level, the field, entity, and model at which the error occurred, in uppercase characters.   
OBJECT=_Entity_._Model_ |  When TOPIC=KEY or TOPIC=OCC, the entity and model at which the error occurred, in uppercase characters.  When TOPIC=SYNTAX and the error occurred at entity level, the entity and model at which the error occurred, in uppercase characters.   
ERROR=_ErrorValue_ |  The value of $error.   
STATUS=_StatusValue_ |  The value of $status. Typically this is a negative value.   
  
## Use

Allowed in form, session service, entity service, and service components (and in report components that are not self-contained). 

## Example: Non-Contiguous Range Check

The following example uses the $dataerrorcontext function: 

     ; trigger: Validate Field
    ; Example: non-contiguous range check
    
    if (DISCOUNT = -100 | (DISCOUNT >= 0 & DISCOUNT <= 100))
       return(0)
    else
       return(-1)
    endif
    done
    ; trigger Leave Field
    
    if ($fieldendmod)
       if (CUSTCODE = "Special")
          $prompt = SPECIAL_DISCOUNT
          field_syntax DISCOUNT, "DIM"
       else
          field_syntax DISCOUNT, ""
       endif
       if ($status = -1) message $text(1234)
    endif
    done
    
    ; trigger: On Error (field)
    
    variables
       string problem
    endvariables
    getitem/id problem, $dataerrorcontext, "topic"
    message "You have a %%problem%%% problem to resolve."
    return(-1)

**Proc**  

validate

validatefield

validatekey

validateocc

$procerror

$status

**Triggers**  

Validate Field

Validate Key

Validate Occurrence