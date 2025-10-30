[📋 Table of Contents](../toc.md)

---

# $fieldcheck

Return or set the requirement for field checking. 

$fieldcheck{(Field)} 

$fieldcheck{(Field)} = Expression

set | reset $fieldcheck{(Field)} 

## Parameters

Fieldfield name;optional;can be a literal name, string, variable, functions, parameter or reference to a field. It can optionally contain a qualified field name, for example MYFLD.MYENT. If omitted, the current field is used. 

## Return Values

Table 1. Values returned in $fieldcheck Value  |  Meaning   
---|---  
0  |  0, if field checking is _not_ currently enabled.   
1  |  1, if field checking is currently enabled.   
  
When $fieldcheck is used as the target of an assignment, $status is set: 

Table 2. Values returned in $status  Value  |  Meaning   
---|---  
""  | Field checking could not be enabled. This usually means that Field is not present, or does not exist.   
1 | Field checking was successfully enabled.   
  
If an error occurs $procerror contains a negative value that identifies the exact error. 

Table 3. Values of $procerror Commonly Returned Following Field-Level Proc FunctionsValue  |  Error constant  |  Meaning   
---|---|---  
-1101  |  <UPROCERR_FIELD> |  An incorrect field name was provided; either the field name is not valid syntactically or the field is not available in the component.   
  
## Use

Allowed in form and service components (and in report components that are not self-contained). 

## Description

$fieldcheck returns a value that indicates whether validation should be carried out for Field the next time it occurs. 

If $fieldcheck indicates that validation is demanded, validation is performed regardless of whether validation is actually required. (Validation is required when both $fieldmod and $fieldvalidation are 1, indicating that the field has been modified, but has not yet been validated). 

Validation can occur when the user leaves the field (for example, with ^NEXT_FIELD, ^PREV_FIELD, or a mouse click); when an explicit validation statement is encountered (for example, validatefield); or when a store statement is encountered. It includes syntax checks, the activation of the Validate Field trigger, and, in forms only, the activation of the Leave Field trigger. After validation completes, $fieldcheck is set to 0. 

## Changing the Value of $fieldcheck

You can also use $fieldcheck as the target in the left-hand side of an assignment. Set $fieldcheck to 1 to require syntax checks for the specified field; set it to 0 to let Uniface take responsibility for validation. For example: 

    $fieldcheck=!$fieldcheck

Since $fieldcheck is essentially a Boolean function, when Expression evaluates to a nonzero value, $fieldcheck becomes 1. 

The following example shows this function being used in the Occurrence Gets Focus trigger: 

    ; trigger: Occurrence Gets Focus
    
    set $fieldcheck(CUST_NUMBER.CUSTOMER)

**Related Information**  

validate

validatefield

validatekey

validateocc

$fieldendmod

$fieldmod

$fieldvalidation

$keycheck

$keymod

$keyvalidation

$occcheck

$occmod

$occvalidation

Leave Field

Validate Field