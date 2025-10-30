[📋 Table of Contents](../toc.md)

---

# $occcheck

Return or set the requirement for checking an occurrence. 

$occcheck{(Entity )} 

$occcheck{(Entity )} = Expression

set | reset $occcheck {(Entity)}

## Parameters

  * _Entity_ entity name; can be a literal name, string, variable, function, parameter, or indirect reference to a field. If omitted, the current entity is used. 

  * Expressionexpression that evaluates to a numeric value, explicitly setting the value of $occcheck. When Expression evaluates to a nonzero value, $occcheck becomes 1. 

## Return Values

Table 1. Values returned in $occcheck Value  |  Meaning   
---|---  
0  | Occurrence checking is _not_ enabled.   
1  | Occurrence checking is currently enabled.  
  
When $occcheck is used as the target of an assignment, $status is set: 

Table 2. Values returned in $status  Value  |  Meaning   
---|---  
""  | Occurrence checking could not be enabled. This usually means that Entity is not present or does not exist.   
1  | Occurrence checking was successfully enabled.   
  
## Use

Allowed in form and service components (and in report components that are not self-contained). 

## Description

$occcheck indicates whether the current occurrence of Entity is to be validated the next time that validation can occur. 

If $occcheck indicates that validation is demanded, validation is performed regardless of whether validation is actually required. (Validation is required when both $occmod and $occvalidation are 1, indicating that the occurrence has been modified, but has not yet been validated.) 

Validation can occur when:

  * The user leaves the occurrence (for example, with ^NEXT_OCC or a mouse click)

An explicit validation statement is encountered (for example, validateocc)

A store statement is encountered. 

Validation includes syntax checks for each field in the entity, activation of the Validate Occurrence trigger, and, in forms only, activation of the Leave Modified Occurrence trigger. After validation completes, $occcheck is set to 0. 

You can also set the value of $occcheck as a Proc assignment. Set $occcheck to 1 to require checking for the specified entity; set it to 0 to let Uniface take responsibility for validation. For example: 

    $occcheck=!$occcheck

The following example shows how to use this function in the Occurrence Gets Focus trigger: 

    ; trigger: Occurrence Gets Focus
    
    set $occcheck(CUSTOMER)

This use of the function $occcheck causes the Leave Modified Occurrence trigger in the form to behave like a Leave Occurrence trigger. 

**Related Information**  

validate

validatefield

validatekey

validateocc

[$fieldcheck](fieldcheck.md "Return or set the requirement for field checking.")

[$fieldendmod](fieldendmod.md "Return the modification status of a field when the field is exited.")

[$fieldmod](fieldmod.md "Return the modification status of a field.")

[$keycheck](keycheck.md "Return or set the requirement for checking a key.")

[$keymod](keymod.md "Return an indication if the specified key has been modified.")

$occmod

$occvalidation

Leave Modified Occurrence

Validate Occurrence